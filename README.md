# Machine Learning for Intrusion and Malware Detection

Exam project for **MC104 – AI for Cyber Security** (Master in Cybersecurity, Kristiania University College). It looks at three classic security datasets and asks how far simple machine learning models can go. On **UNSW-NB15**, a regression model trained only on benign traffic tries to flag attacks without labels. On **NSL-KDD**, it tests whether logistic regression's linear-separability assumption holds. On **Malimg**, it treats malware binaries as images and compares CNN architectures. The full write-up is in [`report.pdf`](report.pdf).

> [!WARNING]
> **This is an exam and learning project, not production software.**
> The code is experimental and was written to answer exam questions. It has not been built, tested or hardened for real-world use. Please do **not** fork or deploy it as an intrusion detection system or malware detector. Use it only as a learning reference.

---

## Q1 – Anomaly detection without labels (UNSW-NB15)

**Goal:** model normal network behaviour with regression and flag traffic that deviates from it, without using attack labels during training.

**Method**
- Cleaned the data (no NaN/inf values; about 45% of training rows were duplicates and were removed).
- Chose `synack` as the target because it shows a stable pattern under benign traffic, with `tcprtt` as the predictor.
- Trained `LinearRegression` **only on benign samples** (R² = 0.87 on benign train data).
- Suspicion criterion: a test sample is suspicious when its prediction error deviates from the mean benign error by more than 3σ, that is |e − μ| > 3σ.

**Key result:** only **15.8%** of attacks were flagged. Detection ranged from 29.5% for Worms and 26.9% for Fuzzers down to 3.4% for Backdoor. Malicious traffic is not always statistically unusual, so a single-feature regression baseline is not a reliable detector.

![Distribution of attack categories in the UNSW-NB15 test set](images/attack-categories-unsw-nb15.png)

## Q2 – When linear models break (NSL-KDD)

**Goal:** check whether logistic regression's linear-separability assumption holds for intrusion detection with only 5 security-driven features.

**Method**
- Explored attack behaviour per protocol, service and flag to pick features (`protocol_type`, `service`, `flag`, `duration`, `src_bytes`).
- Compared several 5-feature sets with `LogisticRegression`.
- Ran binary (normal vs attack) and multiclass (Normal / DoS / Probe / R2L / U2R) classification.
- Changed the feature space without changing the model: one-hot encoding instead of label encoding, plus min-max scaling.

**Key results**

| Setting | Test accuracy |
|---|---|
| Binary, best 5-feature set | **78.6%** |
| Multiclass, label-encoded features | **62.0%** |
| Multiclass, one-hot feature space | **70.1%** |

The test set includes attack types that are not in the training set, and rare classes such as U2R and R2L are hard to separate linearly. Accuracy drops sharply when moving from binary to multiclass.

![NSL-KDD: attack vs normal in training, attack categories in test](images/attacklabels-nsl-kdd.png)

## Q3 – Malware as images (Malimg)

**Goal:** classify 25 malware families by turning binaries into grayscale images and training CNNs.

**Method**
- Images resized to 128×128 grayscale; train/validation/test split of 7,459 / 923 / 957 samples.
- Compared three models, each trained for 10 epochs with Adam (lr = 0.001):
  1. a simple 3-layer CNN;
  2. ResNet18 trained from scratch (input layer changed to 1 channel);
  3. ResNet18 with ImageNet pre-trained weights (transfer learning).

**Key results (validation set)**

| Model | Accuracy | Macro F1 |
|---|---|---|
| Simple CNN | 98% | 0.95 |
| ResNet18 from scratch | 98% | 0.93 |
| ResNet18 transfer learning | 97% | 0.91 |

All models reach high accuracy, but macro F1 shows that a few small, visually similar families (for example Autorun.K and the C2LOP variants) are still misclassified. A deeper model did not beat the simple CNN on this dataset.

![Sample Malimg images: Adialer.C, Fakerean, Obfuscator.AD](images/malwarefamilies.png)

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── report.pdf                  # Full exam report
├── images/                     # Figures used in this README
├── UNSW_NB15/
│   └── unsw-nb15.ipynb         # Q1 – regression-based anomaly detection
├── KDD-NSL/
│   └── kdd-nsl.ipynb           # Q2 – logistic regression
└── maligm.ipynb                # Q3 – CNNs on Malimg (written for Google Colab)
```

The datasets are **not included** in this repository. Download them as described below.

## How to run

**Python:** 3.11 or newer (the notebooks were run with Python 3.13; the Malimg notebook was run on Google Colab with a GPU).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

**Datasets**

| Dataset | Source | Where the notebook expects it |
|---|---|---|
| UNSW-NB15 (parquet) | [Kaggle – dhoogla/unswnb15](https://www.kaggle.com/datasets/dhoogla/unswnb15) | `UNSW_NB15_training-set.parquet` and `UNSW_NB15_testing-set.parquet` in the notebook's working directory |
| NSL-KDD | [University of New Brunswick (CIC)](https://www.unb.ca/cic/datasets/nsl.html), also mirrored on Kaggle | `KDDTrain+.txt` and `KDDTest+.txt` (the notebook uses Windows-style paths; adjust them for your OS) |
| Malimg | [Kaggle – manmandes/malimg](https://www.kaggle.com/datasets/manmandes/malimg) | Downloaded and unzipped by the notebook itself with the Kaggle CLI (you need your own Kaggle API token) |

## Author

**Eduardo Domínguez López**, Erasmus exchange student, Kristiania University College.
MC104 AI for Cyber Security, February 2026.
