# Prompt-Injection Obfuscation Benchmark

This repository accompanies **“A Controlled Evaluation of Obfuscation Robustness and Inference Latency Across Prompt-Injection Detection Approaches.”** It contains the executed experiment notebook, final result matrix, supplementary audits, reproducibility metadata, figures, and manuscript source.

## Authors

- **Aisha Batool** (first author), University of Haripur — aishaxjadoonxa@gmail.com — ORCID: 0009-0003-6156-5443
- **Ayesha Sajjad** (second author), University of Haripur — ayeshasajjad740@gmail.com

## Study overview

The study compares three prompt-injection text detectors: (1) a regular-expression rule-based detector, (2) an `all-MiniLM-L6-v2` sentence-embedding pipeline followed by XGBoost, and (3) a fine-tuned `distilbert-base-uncased` classifier. They are evaluated on the original held-out test split and nine synthetic obfuscation conditions: low, medium, and high intensity homoglyph substitution, spacing/zero-width insertion, and partial-word Base64 encoding.

The held-out test split contains 2,101 examples. The final result matrix contains 30 rows (10 conditions × 3 detectors). Baseline F1 is 0.0226 for the rule-based detector, 0.9046 for embedding + XGBoost, and 0.9585 for DistilBERT. Under high-intensity homoglyph substitution, DistilBERT F1 is 0.6742 and FPR is 0.9543. Under high-intensity partial-word Base64 encoding, both learned detectors predict every sample as an injection (FPR = 1.0000; F1 = 0.6669). These findings are specific to the dataset, transformations, and implementations evaluated.

## Repository contents

```text
README.md
reproducibility.md
Environment.txt
requirements.txt
main.tex
main.pdf
experimental_notebook_executed.ipynb
reproducibility_manifest.json
figures/{f1_by_condition,fpr_by_condition,latency_by_condition}.png
results/final_obfuscation_results.csv
results/obfuscation_results.csv
results/obfuscation_audit.csv
results/token_length_audit.csv
results/distilbert_truncation_comparison.csv
results/encoding_{low,medium,high}.csv
```

## Reproduce the experiment

1. Start a fresh Python GPU notebook runtime with internet access. The recorded run used an NVIDIA Tesla T4 and CUDA-enabled PyTorch.
2. Check the runtime's PyTorch/CUDA installation before installing dependencies. Do not replace a working CUDA-enabled PyTorch build with an arbitrary default pip wheel. See `Environment.txt`.
3. Install missing dependencies from `requirements.txt`.
4. Run `experimental_notebook_executed.ipynb` from top to bottom. It pins the dataset revision and random seed. Training and full evaluation require downloading the dataset and pretrained model artifacts.
5. Run the final archival audit cell. It checks the 30-row matrix, conditions, detectors, confusion-matrix-derived metrics, and three-run latency medians, then writes the reproducibility manifest.
6. Compare any regenerated CSV with `results/final_obfuscation_results.csv`. If it differs, investigate and regenerate the manuscript tables and figures before replacing the archived result.

Detailed instructions are in [`reproducibility.md`](reproducibility.md). Recorded versions and known environment gaps are in [`Environment.txt`](Environment.txt).

## Results and measurement caveats

The archived `results/final_obfuscation_results.csv` is the primary matrix used by the manuscript. Its SHA-256 digest is recorded in `reproducibility_manifest.json`. Latencies are median per-sample timings from batched evaluation in one Tesla T4 environment, not hardware-independent or single-request production latency. In the high-encoding condition, 34/2,101 samples (1.62%) exceed DistilBERT's 128-token limit. A 128-versus-256 sensitivity test for that condition yielded identical classification metrics; this does not prove truncation is irrelevant in all conditions.

## Data and code

- Dataset: https://huggingface.co/datasets/S-Labs/prompt-injection-dataset
- Dataset revision: `002a9dd18514abd021869823d6b0429b38606d99`
- Project repository: https://github.com/aishakhanjadoon/prompt-injection-obfuscation-benchmark

The exact immutable revisions of the pretrained model/tokenizer artifacts were not recorded. Check dataset and model licenses/terms before reuse or redistribution.

## Declarations and contributions

The authors declare no competing interests. This research received no external funding. Ethics approval was not applicable because the study uses a publicly available dataset and does not involve human participants or collection of new personal data. Aisha Batool was primarily responsible for programming, experiments, data analysis, and initial paper writing. Ayesha Sajjad contributed to the research and reviewed the paper.

## Citation

Cite the manuscript by its title and author list until a preprint or publication identifier is assigned. Add the permanent identifier here when available.
