# Website Phishing Detection Using Machine Learning

**Developed by:** Arijit Musib  
**University:** Brainware University  
**Course:** Master of Computer Applications (MCA)

## Project Overview

Website Phishing Detection is a machine learning project that identifies whether a website is legitimate or potentially phishing.

Phishing websites are designed to trick users into sharing sensitive information such as passwords, banking details, and personal information.

This project uses website-related features and machine learning classification algorithms to distinguish between legitimate and phishing websites.

## Objectives

- Detect potentially fraudulent and phishing websites.
- Apply machine learning algorithms for binary classification.
- Compare different classification models.
- Evaluate model performance using standard metrics.
- Predict whether a website is legitimate or phishing based on its features.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Machine Learning Algorithms

The following algorithms are implemented:

1. **Logistic Regression** – A classification algorithm used for binary prediction.
2. **Decision Tree Classifier** – Classifies websites using decision-making rules.
3. **Random Forest Classifier** – Combines multiple decision trees to improve prediction performance.

## Dataset Information

The project uses a phishing website dataset containing:

- **Total records:** 11,054
- **Total columns:** 32
- **Input features:** 30 after removing the row identifier
- **Target column:** `class`

The target values are converted as follows:

| Original value | Prediction label |
|---|---|
| -1 | Phishing (1) |
| 1 | Legitimate (0) |

The dataset includes website characteristics such as URL length, HTTPS usage, domain registration, subdomains, website traffic, and other security-related features.

## Project Structure

```text
Website-Phishing-Detection/
│
├── Website_Phishing_Detection.ipynb
├── phishing.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/arijitmusib95/Website-Phishing-Detection.git
```

### 2. Open the project folder

```bash
cd Website-Phishing-Detection
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment (Windows)

```powershell
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
python -m jupyter notebook
```

Open `Website_Phishing_Detection.ipynb` and run the cells from beginning to end.

## Model Evaluation

The project evaluates the trained models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- 5-Fold Cross-Validation

GridSearchCV is also used for hyperparameter tuning.

Actual model performance should be reported from the notebook after successfully executing all cells.

## Prediction Output

The model predicts one of two classes:

- **Phishing (1):** The website is classified as potentially fraudulent.
- **Legitimate (0):** The website is classified as legitimate.

## Limitations

- The model depends on the quality and representativeness of the training dataset.
- Predictions are based on extracted website features rather than a live website security scan.
- A machine learning prediction cannot guarantee that a website is safe.
- Model performance on the dataset may differ from performance on real-world websites.

This project is developed for educational and academic purposes. It should not be used as the only method for making cybersecurity decisions.

## Future Improvements

- Develop a web application for user-friendly phishing detection.
- Integrate real-time URL feature extraction.
- Improve model performance using additional datasets.
- Explore advanced machine learning and deep learning techniques.
- Build a browser extension for phishing website warnings.

## Author

**Arijit Musib**  
MCA Student, Brainware University

GitHub: https://github.com/arijitmusib95

---

**Project:** Website Phishing Detection Using Machine Learning  
**Purpose:** Academic Data Science Project
