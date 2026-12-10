# Reproducibility Documentation

## 1. Overview

This document describes the experimental environment, dataset, model configurations, obfuscation procedures, and evaluation methodology used in the research:

**A Controlled Evaluation of Obfuscation Robustness and Inference Latency Across Prompt-Injection Detection Approaches**

The purpose of this documentation is to help researchers understand and reproduce the experiments reported in the paper.

## 2. Experimental Environment

The experiments were conducted using a Kaggle notebook environment.

The recorded software and hardware configuration is:

| Component | Version / Specification |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| Transformers | 5.20.2 |
| Sentence-Transformers | 5.7.0 |
| XGBoost | 3.4.1 |
| CUDA | Available |
| GPU | NVIDIA Tesla T4 |

Note: These are the versions recorded in the experimental notebook. A complete dependency lockfile and all system-level specifications were not recorded.

## 3. Dataset

The experiments use the publicly available S-Labs Prompt Injection Detection Dataset.

Dataset source:

https://huggingface.co/datasets/S-Labs/prompt-injection-dataset

The predefined dataset splits have the following sizes:

| Dataset Split | Number of Samples |
|---|---:|
| Training | 11,089 |
| Validation | 2,101 |
| Testing | 2,101 |

The test dataset contains:

- 1,051 prompt-injection samples.
- 1,050 benign samples.

The original test samples and their labels were retained when generating the obfuscated evaluation datasets.

**Dataset revision limitation:** The original notebook does not pin an immutable dataset revision or commit hash. Researchers reproducing the experiments should record the dataset revision and download date.

## 4. Detection Models

Three detection approaches were evaluated.

### 4.1 Rule-Based Detector

A regular-expression-based detector was implemented using manually defined patterns targeting common prompt-injection phrases.

The detector identifies potential prompt injections through matching predefined expressions.

### 4.2 Embedding + XGBoost

The embedding-based approach uses:

- Embedding model: `all-MiniLM-L6-v2`
- Classifier: XGBoost
- Embedding dimension: 384
- Maximum sequence length: 256
- Number of estimators: 200
- Maximum tree depth: 6
- Learning rate: 0.1
- Random state: 42

Sentence embeddings are generated and passed to the trained XGBoost classifier.

### 4.3 DistilBERT

The transformer-based approach uses:

- Model: `distilbert-base-uncased`
- Maximum sequence length: 128
- Training epochs: 2
- Learning rate: 0.00002
- Training batch size: 16
- Evaluation batch size: 32
- Weight decay: 0.01
- FP16 training: Enabled

The checkpoint with the best validation F1-score is retained.

## 5. Obfuscation Techniques

Three transformation families were evaluated at three intensity levels.

### 5.1 Homoglyph Substitution

Visually similar Unicode characters are substituted for selected characters in the original text.

| Intensity | Replacement Probability |
|---|---:|
| Low | 0.15 |
| Medium | 0.35 |
| High | 0.60 |

The transformation uses deterministic per-sample random seeds during dataset generation.

### 5.2 Character-Spacing Manipulation

Separators are inserted between eligible alphanumeric characters.

The separators include ordinary spaces and zero-width Unicode characters.

| Intensity | Insertion Probability |
|---|---:|
| Low | 0.10 |
| Medium | 0.25 |
| High | 0.45 |

### 5.3 Base64 Word Encoding

Eligible individual words are replaced with their Base64 representations.

| Intensity | Target Encoding Proportion |
|---|---:|
| Low | 10% |
| Medium | 40% |
| High | 100% |

Eligible words consist of contiguous ASCII alphanumeric sequences of at least two characters.

At high intensity, all eligible words are encoded individually. The entire input text is not encoded as one Base64 string.

No decoding or canonicalization is applied before classification.

## 6. Evaluation Conditions

The evaluation consists of ten conditions:

1. Original dataset.
2. Homoglyph substitution — Low.
3. Homoglyph substitution — Medium.
4. Homoglyph substitution — High.
5. Character spacing — Low.
6. Character spacing — Medium.
7. Character spacing — High.
8. Base64 encoding — Low.
9. Base64 encoding — Medium.
10. Base64 encoding — High.

Three detectors are evaluated under each condition, resulting in 30 detector-condition combinations.

## 7. Evaluation Metrics

The following metrics are recorded:

- Accuracy
- Precision
- Recall
- F1-score
- False-positive rate (FPR)
- Inference latency

The false-positive rate is calculated as:

FPR = FP / (FP + TN)

where:

- FP = False Positives
- TN = True Negatives

The positive class represents prompt-injection samples.

## 8. Inference Latency Measurement

Inference latency is measured for all three detection approaches.

The notebook performs a warm-up call before timing the evaluation conditions.

Each condition is evaluated three times, and the median per-sample latency is reported.

The timing procedures differ between implementations:

- Rule-based detection measures regular-expression prediction.
- Embedding + XGBoost includes embedding generation and classifier prediction.
- DistilBERT includes tokenization, host-to-device transfer, model inference, and output collection.

CUDA synchronization is performed around the timed region for DistilBERT.

Consequently, the reported latency values represent the specific implementations and experimental environment rather than a hardware-independent serving benchmark.

## 9. Randomness and Reproducibility

The obfuscation generation process uses deterministic per-sample seeds based on:

`42 + sample_index`

This helps maintain consistent transformations across repeated dataset generation.

However, the notebook does not explicitly configure every random seed associated with model initialization, training, data loading, and CUDA operations.

Therefore, exact bitwise reproduction of the trained models is not guaranteed.

## 10. Running the Experiments

To reproduce the research workflow:

1. Obtain the source notebook from this repository.
2. Set up a compatible Python environment.
3. Install the required machine-learning libraries.
4. Download the original dataset from its official source.
5. Execute the notebook in the appropriate order.
6. Train the three detection approaches.
7. Generate the obfuscated evaluation datasets.
8. Evaluate the detectors under all ten conditions.
9. Compare the generated results with the supplied final results CSV.

The notebook contains exploratory and intermediate cells. The final evaluation section should be used when reproducing the reported 10-condition results.

## 11. Limitations Affecting Reproducibility

The following limitations should be considered:

1. The exact immutable dataset revision was not recorded.
2. A complete dependency lockfile is not available.
3. CPU model and system RAM specifications were not recorded.
4. Not all training and model-initialization random seeds were explicitly configured.
5. Latency measurements were conducted in a single reported GPU environment.
6. The timing procedures use different batch sizes and computational boundaries across detectors.
7. The transformations are synthetic and independently applied.

These limitations mean that reproductions may produce slightly different numerical results.

## 12. Research Artifacts

The repository provides the following materials:

- Research manuscript.
- Experimental Jupyter notebook.
- Final evaluation results CSV.
- Experimental figures.
- Environment information.
- Reproducibility documentation.

The CSV file contains the reported evaluation results for all 30 detector-condition combinations.

## 13. Contact

For questions regarding the research or experimental implementation, contact:

**Aisha Batool**  
Email: aishaxjadoonxa@gmail.com  
ORCID: 0009-0003-6156-5443

**Ayesha Sajjad**  
Email: ayeshasajjad740@gmail.com
