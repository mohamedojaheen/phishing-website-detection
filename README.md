# Phishing Website Detection

**A neural network that flags phishing sites from URL and page features.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Results

Tested on 2,211 held-out sites:

| Model | Test accuracy | F1 (weighted) |
|---|---|---|
| Deep neural network | 96.79% | 0.97 |
| Deep neural network with early stopping and tuning | 96.43% | 0.96 |

The tuned model scored slightly lower overall, but caught more of class 1 (recall 0.98 against 0.97).

## Dataset

[UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites): 11,055 samples with 30 features such as IP address in URL, URL length, SSL state and domain age.

## Pipeline

```mermaid
flowchart LR
    A[Download data] --> B[Explore and visualise]
    B --> C[80/20 split]
    C --> D[Train DNN]
    D --> E[Tune]
    E --> F[Evaluate]
```

## Run it

```bash
pip install -r requirements.txt notebook
jupyter notebook phishing_detection.ipynb
```

Background and write-up: [proposal](proposal.pdf) and [final report](final_report.pdf).
