# Phishing Website Detection

**A neural network that decides whether a website is phishing from 30 properties of its URL, certificate and page.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Dataset

[UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites): **11,055 sites, 30 features**, no missing values.

| Family | Example features |
|---|---|
| Address bar | IP address as host, URL length, shortening service, `@` symbol, `//` redirect, hyphen in domain, sub-domains |
| Certificate and domain | SSL state, registration length, domain age, DNS record, `https` in the domain |
| Page behaviour | External resources, anchor targets, form handler, pop-ups, iframes, disabled right click, mouse-over tricks |
| Reputation | Web traffic, page rank, search index, inbound links, blocklist statistics |

## Workflow

```mermaid
flowchart LR
    A[Download] --> B[Explore<br/>balance, heatmap, histograms]
    B --> C[Map labels to 0 and 1]
    C --> D[Stratified 80/20 split]
    D --> E[Baseline network]
    D --> F[Regularised network]
    E --> G[Evaluate]
    F --> G
```

## Models

| | Baseline | Tuned |
|---|---|---|
| Hidden layers | 64, 32 (ReLU) | 128, 64 (ReLU) |
| Dropout | none | 0.3 after each layer |
| Optimiser | Adam, default rate | Adam, 0.0005 |
| Stopping | fixed epochs | early stopping, patience 5 |
| Output | sigmoid, binary cross-entropy | same |

## Results on 2,211 held-out sites

| Model | Accuracy | Test loss |
|---|---|---|
| Baseline | **96.79%** | 0.079 |
| Tuned | 96.43% | 0.079 |

| Class | Baseline precision / recall / F1 | Tuned precision / recall / F1 | Sites |
|---|---|---|---|
| 0 | 0.97 / 0.96 / 0.96 | 0.97 / 0.95 / 0.96 | 980 |
| 1 | 0.97 / 0.97 / 0.97 | 0.96 / 0.98 / 0.97 | 1,231 |

**What this shows:** tuning did not help. Under the dataset's usual encoding, class 0 is phishing, so the tuned model actually missed slightly more phishing sites. The simpler network is the better choice here.

## Run it

```bash
git clone https://github.com/mohamedojaheen/phishing-website-detection.git
cd phishing-website-detection
pip install -r requirements.txt notebook
jupyter notebook phishing_detection.ipynb
```

The notebook downloads the data itself.

## Files

| File | Contents |
|---|---|
| `phishing_detection.ipynb` | Exploration, training, tuning and evaluation |
| `proposal.pdf` | Problem, literature review and plan |
| `final_report.pdf` | Method and conclusions |

## Limitations and next steps

- The features are pre-extracted. A deployable detector needs code to compute them from a live URL.
- The dataset is dated, and phishing tactics move quickly.
- Next: compare with gradient boosting, choose a threshold that favours catching phishing, and explain predictions per feature.
