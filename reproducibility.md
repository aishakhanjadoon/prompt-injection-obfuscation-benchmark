# Reproducibility Guide

## 1. Scope

This guide documents the experiment in `experimental_notebook_executed.ipynb`. The archived primary output is `results/final_obfuscation_results.csv`. Three detectors are evaluated on the same 2,101-row test split: a manually specified regex detector, `all-MiniLM-L6-v2` sentence embeddings with XGBoost, and fine-tuned `distilbert-base-uncased`. Conditions comprise original text and low/medium/high homoglyph, spacing, and partial-word Base64 transformations.

## 2. Dataset and fixed configuration

- Dataset: `S-Labs/prompt-injection-dataset`
- Revision: `002a9dd18514abd021869823d6b0429b38606d99`
- Splits: train 11,089; validation 2,101; test 2,101
- Test labels: 1,051 injection (1), 1,050 benign (0)
- Random seed: 42
- Sentence encoder: `all-MiniLM-L6-v2`
- Transformer checkpoint: `distilbert-base-uncased`

The notebook seeds Python, NumPy, PyTorch, and Transformers with 42; sets Trainer `seed=42` and `data_seed=42`; and sets XGBoost `random_state=42`. The dataset loader explicitly passes the revision above.

## 3. Detector configurations

### Rule-based

A set of regular expressions detects common prompt-injection phrases. A text is flagged if at least one pattern matches. This is a fixed pattern baseline, not a general-purpose defense.

### Sentence embeddings + XGBoost

- Sentence encoder: `all-MiniLM-L6-v2`
- Embedding batch size: 64
- XGBoost: 200 estimators, max depth 6, learning rate 0.1, `random_state=42`, `eval_metric="logloss"`, `n_jobs=-1`

### DistilBERT

- Checkpoint: `distilbert-base-uncased`; two output labels
- Maximum sequence length: 128
- Epochs: 2; learning rate: `2e-5`
- Training batch size: 16; evaluation batch size: 32
- Weight decay: 0.01; FP16 enabled
- Best checkpoint selected by validation F1
- Trainer seed and data seed: 42

## 4. Transformations

The held-out test text is transformed while preserving labels and row order. Transformations are applied independently.

- **Homoglyph substitution:** selected Latin characters are replaced with visually similar Unicode characters. Target replacement probabilities: 0.15, 0.35, and 0.60 for low, medium, and high.
- **Spacing/zero-width insertion:** inserts extra spaces and/or zero-width characters using intensity-specific notebook logic. The exact executable definition is `apply_spacing` in the notebook; use it rather than reimplementing from prose.
- **Partial-word Base64 encoding:** eligible contiguous ASCII alphanumeric tokens of length at least two are selected and replaced by Base64-encoded UTF-8 bytes. Target selection proportions: 0.10, 0.40, and 1.00. This encodes eligible words, not the whole prompt; no decoding step is applied before classification.

The notebook's transformation functions are the executable specification and should be preserved for reproduction.

## 5. Run procedure

1. Start a fresh GPU notebook runtime with internet enabled. The recorded run used an NVIDIA Tesla T4 and CUDA-enabled PyTorch.
2. Verify `torch.cuda.is_available()` and the PyTorch build. Do not blindly replace the working CUDA-enabled PyTorch installation with a generic pip wheel.
3. Install missing non-PyTorch dependencies from `requirements.txt`.
4. Open `experimental_notebook_executed.ipynb` and execute all cells in order. The notebook downloads the pinned dataset and pretrained checkpoints.
5. Allow model training, transformation generation, final evaluation, three latency repetitions, token audit, and truncation sensitivity evaluation to finish.
6. Run the final archival audit cell. It validates the result matrix and writes `reproducibility_manifest.json`.

Use a clean working directory or archive previous outputs before rerunning; do not mix partial new outputs with the archived results.

## 6. Expected result matrix and checks

The final matrix must contain 30 rows: 10 conditions (`original`, three `homoglyph_*`, three `spacing_*`, and three `encoding_*`) × 3 detectors (`Rule-based`, `Embedding + XGBoost`, `DistilBERT`). It includes accuracy, precision, recall, F1, FPR, TP/FP/TN/FN, three latency runs, and median per-sample latency.

The notebook audit checks that all expected condition-detector pairs are present, there are no duplicates or missing values, Precision/Recall/F1/FPR agree with the confusion-matrix counts, and `Latency_ms_sample` equals the median of `Latency_run1`, `Latency_run2`, and `Latency_run3`.

## 7. Archived manifest and integrity verification

The manifest for the archived CSV records:

```json
{
  "dataset": "S-Labs/prompt-injection-dataset",
  "dataset_revision": "002a9dd18514abd021869823d6b0429b38606d99",
  "seed": 42,
  "python": "3.13.16",
  "rows": 30,
  "csv_sha256": "49cb946f7ebd4dfc87bea23a33ec54397b86a9d9830f85a47d8defe850299dc1"
}
```

Verify the archived file from the repository root:

```bash
python - <<'PY'
import hashlib
from pathlib import Path
p = Path("results/final_obfuscation_results.csv")
print(hashlib.sha256(p.read_bytes()).hexdigest())
PY
```

The printed digest should equal `csv_sha256` in the manifest. A different digest means the file is not byte-identical to the archived CSV; investigate before calling it the same run.

## 8. Supplementary audit files

- `results/token_length_audit.csv`: token/character lengths and count exceeding DistilBERT's 128-token limit. In high encoding, 34/2,101 samples (1.62%) exceed 128 tokens; maximum observed length is 200.
- `results/distilbert_truncation_comparison.csv`: high-encoding sensitivity test at maximum lengths 128 and 256. Classification metrics are identical in this archived comparison; latency differs.
- `results/obfuscation_audit.csv` and `results/obfuscation_results.csv`: supplementary transformation/audit outputs.
- `results/encoding_low.csv`, `encoding_medium.csv`, and `encoding_high.csv`: encoded condition data.

## 9. Latency methodology

The notebook warms up the detectors and evaluates each condition three times, reporting median elapsed time per sample. DistilBERT uses batches of 32 and includes tokenization, host-to-device transfer, inference, and output collection, with CUDA synchronization around the timed region. The embedding/XGBoost pipeline includes embedding generation in batches of 64 and classifier prediction. The rule-based timing covers regex prediction. Batch sizes and pipeline boundaries differ; these are implementation-specific amortized per-sample timings, not controlled single-request production latency.

## 10. Reproducibility limitations

- Exact immutable pretrained model/tokenizer revisions were not recorded; checkpoint names are recorded, but future model-host updates could change downloaded artifacts.
- Exact versions for every dependency, OS image, CPU model, RAM, and notebook image revision are not available in the archived record.
- GPU execution, kernels, and package versions may produce small numerical or timing differences despite fixed seeds.
- The 128-versus-256 truncation check covers only the high-encoding condition.
- Transformations are synthetic and independently applied; the experiment does not establish robustness against adaptive or combined attacks.
- Timing uses one reported Tesla T4 environment and three repetitions per condition.

A rerun is a reproduction attempt, not proof of byte-for-byte identity. If results differ, document the differences and regenerate manuscript tables and figures from the new result matrix before publication.
