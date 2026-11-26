# Website Phishing Detection using Machine Learning

## Overview
A machine-learning project that classifies websites as **Legitimate** or **Phishing** from 31 website-related input features.

The notebook compares:
- Logistic Regression
- Decision Tree
- Random Forest

It evaluates models using accuracy, precision, recall, F1-score, confusion matrices, classification reports, and 5-fold cross-validation. It also performs hyperparameter tuning and saves the selected model.

## Dataset
`phishing.csv` contains 11,054 rows and 32 columns in the supplied file. The target column is `class`:
- `-1` = phishing
- `1` = legitimate

The notebook converts these labels to:
- `0` = legitimate
- `1` = phishing

The `Index` column is removed before training because it is only a row identifier.

## Run locally (Windows)
1. Install Python 3.10 or later.
2. Open this folder in VS Code.
3. Open Terminal in VS Code and create a virtual environment:

   ```bash
   py -m venv .venv
   .venv\\Scripts\\activate
   ```

4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```bash
   python -m jupyter notebook
   ```

6. Open `Website_Phishing_Detection.ipynb` and choose **Kernel → Restart & Run All** (or **Run All**).

The notebook reads `phishing.csv` from the same folder and saves `phishing_detection_model.pkl`, `new_website_data.csv`, and `prediction_results.csv` when those cells run.

## Important
This is an academic demonstration based on a fixed, labelled dataset. It does not verify a live URL and should not be treated as a browser security guarantee.
