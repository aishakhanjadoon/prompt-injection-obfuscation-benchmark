# A Controlled Evaluation of Obfuscation Robustness and Inference Latency Across Prompt-Injection Detection Approaches

## Overview

This repository contains the experimental implementation, research notebook, evaluation results, and supplementary materials for our research on the robustness of prompt-injection detection systems against text obfuscation techniques.

The study evaluates three detection approaches under different obfuscation conditions to investigate their classification performance and computational efficiency.

## Authors

**Aisha Batool — First Author and Corresponding Author**

Department of Software Engineering  
University of Haripur, Pakistan

Email: aishaxjadoonxa@gmail.com  
ORCID: 0009-0003-6156-5443

**Ayesha Sajjad — Second Author**

Department of Software Engineering  
University of Haripur, Pakistan

Email: ayeshasajjad740@gmail.com

## Research Objectives

The primary objectives of this research are:

1. Evaluate different prompt-injection detection approaches.
2. Investigate the effect of text obfuscation on detection performance.
3. Compare robustness across different obfuscation intensities.
4. Measure inference latency under transformed input conditions.
5. Examine the relationship between classification performance and computational efficiency.

## Detection Approaches

Three detection approaches were implemented:

1. **Rule-based detection:** Regular-expression patterns targeting common prompt-injection phrases.
2. **Embedding + XGBoost:** Sentence embeddings generated using `all-MiniLM-L6-v2`, followed by an XGBoost classifier.
3. **DistilBERT:** A fine-tuned `distilbert-base-uncased` transformer classifier.

## Dataset

The research uses the publicly available S-Labs Prompt Injection Detection Dataset.

The dataset contains predefined training, validation, and testing splits.

Reported split sizes:

| Split | Samples |
|---|---:|
| Training | 11,089 |
| Validation | 2,101 |
| Testing | 2,101 |

The held-out test dataset contains:

- 1,051 prompt-injection samples.
- 1,050 benign samples.

All obfuscation transformations were applied to the held-out test samples while retaining their original labels.

## Obfuscation Techniques

Three obfuscation families were evaluated at low, medium, and high intensity.

### 1. Homoglyph Substitution

Characters are replaced with visually similar Unicode characters.

| Intensity | Replacement probability |
|---|---:|
| Low | 0.15 |
| Medium | 0.35 |
| High | 0.60 |

### 2. Character-Spacing Manipulation

Spaces and zero-width characters are inserted between eligible alphanumeric characters.

| Intensity | Insertion probability |
|---|---:|
| Low | 0.10 |
| Medium | 0.25 |
| High | 0.45 |

### 3. Base64 Word Encoding

Eligible individual words are replaced with their Base64 representations.

| Intensity | Target proportion |
|---|---:|
| Low | 10% |
| Medium | 40% |
| High | 100% |

At high intensity, all eligible words of length two or greater are encoded. The entire input is not encoded as one Base64 string.

## Experimental Results

The baseline results demonstrate that DistilBERT achieved the highest F1-score on the original test dataset.

| Detector | Baseline F1 |
|---|---:|
| Rule-based | 0.0226 |
| Embedding + XGBoost | 0.9046 |
| DistilBERT | 0.9608 |

Important observations:

- XGBoost experienced substantial degradation under high-intensity homoglyph substitution.
- DistilBERT experienced substantial degradation under high-intensity Base64 word encoding.
- Both learned classifiers classified every sample as prompt injection under high-intensity Base64 encoding.
- Both learned classifiers consequently produced a false-positive rate of 1.0 in that condition.
- Base64 encoding also produced the largest measured latency increase.

These findings are specific to the evaluated dataset, implementations, and transformations.

## Evaluation Metrics

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1-score
- False-positive rate (FPR)
- Inference latency

Latency was measured across three repeated evaluation runs, with the median reported.

## Repository Structure

```text
prompt-injection-obfuscation-benchmark/
│
├── README.md
│
├── manuscript/
│   └── research_paper.pdf
│
├── notebooks/
│   └── notebook.ipynb
│
├── results/
│   └── final_obfuscation_results.csv
│
├── figures/
│   ├── f1_by_condition.png
│   ├── fpr_by_condition.png
│   └── latency_by_condition.png
│
├── documentation/
│   ├── environment.txt
│   └── reproducibility.md
│
└── LICENSE
```

## Experimental Environment

The recorded experimental environment:

| Component | Version |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| Transformers | 5.20.2 |
| Sentence-Transformers | 5.7.0 |
| XGBoost | 3.4.1 |
| GPU | NVIDIA Tesla T4 |
| CUDA | Available |

Experiments were conducted in a Kaggle notebook environment.

## Reproducing the Experiments

To reproduce the experiments:

1. Clone or download this repository.
2. Install Python and the required dependencies.
3. Obtain the original dataset from its public source.
4. Open the experimental notebook.
5. Execute the notebook cells in the appropriate order.
6. Generate the obfuscated test datasets.
7. Evaluate all three detection approaches.
8. Compare the generated results with the supplied CSV file.

Note that the original notebook contains exploratory and intermediate cells. The final evaluation section should be used when reproducing the reported results.

The original dataset revision and all software dependency versions were not fully pinned. Exact bitwise reproduction is therefore not guaranteed.

## Research Materials

This repository provides:

- Original experimental notebook.
- Final evaluation results CSV.
- Research manuscript.
- Experimental figures.
- Environment information.
- Reproducibility documentation.

The original dataset is not redistributed here. Please obtain it from its official source and follow its licensing conditions.

## Research Declarations

**Funding**

This research received no external funding.

**Competing Interests**

The authors declare that they have no competing interests.

**Ethics Approval**

Not applicable. This study uses a publicly available dataset and does not involve the recruitment of human participants or the collection of new personal data.

**Author Contributions**

Aisha Batool led the programming, experimental implementation, data analysis, and initial manuscript preparation. Ayesha Sajjad contributed to the research and reviewed the manuscript.

**Data and Code Availability**

The experimental notebook, derived results, and supplementary research materials are made available through this repository.

## Citation

Please cite this work using its final preprint citation once an arXiv identifier or TechRxiv DOI has been assigned.

Aisha Batool and Ayesha Sajjad, "A Controlled Evaluation of Obfuscation Robustness and Inference Latency Across Prompt-Injection Detection Approaches," 2026.

## License

A suitable license will be added following the authors' decision regarding reuse and redistribution.

The source dataset remains subject to its original license.
