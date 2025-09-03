# 🧬 Breast Cancer Prediction

This project focuses on predicting breast cancer outcomes using machine learning models trained on clinical datasets.
It compares multiple models, including Logistic Regression, Random Forest, and SVM, and provides reusable scripts and notebooks for training and evaluation.


---

## 📂 Project Structure
```
BREAST CANCER PREDICTION
│── data/                  # Raw datasets
│   ├── 77_cancer_proteome.csv
│   ├── clinical_data_breast.csv
│   ├── PAM50_proteins.csv
│
│── model/                 # Trained models + training notebook
│   ├── LogisticRegression.pkl
│   ├── RandomForestClassifier.pkl
│   ├── SVM.pkl
│   ├── Train_model.ipynb
│
│── scripts/               # Helper scripts
│   ├── file.py
│
│── venv/                  # Virtual environment (ignored in git)
│── requirements.txt       # Dependencies
│── README.md              # Project documentation
│── .gitignore
```

---

## 🚀 Features

Preprocessed clinical datasets.

Multiple ML models:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

Saved trained models (*.pkl* files).

Jupyter Notebook for training and evaluation.




---

## ⚙ Installation

### 1. Clone this repository:
```
git clone https://github.com/yourusername/Breast-Cancer-Prediction.git
cd Breast-Cancer-Prediction
```

### 2. Create and activate a virtual environment:
```
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```
### 3. Install dependencies:
```
pip install -r requirements.txt
```
---

## 📊 Usage

### 1️⃣ Train Models (from notebook)

Open the Jupyter notebook:
```
jupyter notebook model/Train_model.ipynb
```
### 2️⃣ Run Predictions (from script)

Use the saved *.pkl* models in `model/` for predictions:
```
python scripts/file.py
```

---
## 📦 Requirements

### Main dependencies:

- Python 3.x
- scikit-learn
- pandas
- numpy

*(See full list in requirements.txt)*


---

## 🙌 Contribution

Feel free to fork this repo and submit pull requests for:

Improving preprocessing

Adding new ML models

Enhancing visualization

#### Team :
- Nganthoiba Yumnam
- Sougrakpam Philemon Meitei
- Raj Sorokhaibam

---