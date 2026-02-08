# 🏦 Binary Classification with a Bank Dataset – Kaggle Playground Series

This repository contains a complete end‑to‑end **machine learning solution** for the Kaggle competition **“Binary Classification with a Bank Dataset – clone”**, part of the **2025 Kaggle Playground Series**.

The goal of this project is to predict whether a bank client will subscribe to a **term deposit** based on their demographic and campaign-related information.

---

## 📌 Competition Overview

* **Platform:** Kaggle
* **Problem Type:** Binary Classification
* **Target Variable:** `y`

  * `1` → Client subscribes to term deposit
  * `0` → Client does not subscribe
* **Evaluation Metric:** ROC-AUC
* **Submission Format:** Probability predictions for each test `id`

---

## 📂 Dataset

The dataset is synthetically generated but closely resembles real-world banking data.

Files used:

* `train.csv` – Training data with features and target `y`
* `test.csv` – Test data (no target column)
* `sample_submission.csv` – Sample submission format

---

## 🧠 Solution Approach

This project follows a standard **Kaggle-style ML pipeline**:

1. Load and inspect the data
2. Separate features and target
3. Encode categorical features using `LabelEncoder`
4. Train a **LightGBM** model
5. Use **Stratified K-Fold Cross-Validation**
6. Evaluate using ROC-AUC
7. Generate prediction probabilities for test data
8. Create a Kaggle-ready submission file

---

## 🚀 Model Used

* **Algorithm:** LightGBM (Gradient Boosting Decision Trees)
* **Why LightGBM?**

  * Excellent performance on tabular data
  * Fast training
  * Strong ROC-AUC optimization

---

## 📊 Validation Strategy

* **Cross-validation:** Stratified K-Fold (5 folds)
* Ensures class balance in each fold
* Prevents overfitting

---

## 📈 Evaluation Metric

**ROC-AUC (Receiver Operating Characteristic – Area Under Curve)**

* Measures how well the model separates positive and negative classes
* Higher is better (range: 0.5 – 1.0)
* Uses predicted probabilities instead of hard labels

---

## 🧪 Results

* Achieves a strong baseline ROC-AUC score
* Suitable for further improvements such as:

  * Feature engineering
  * Hyperparameter tuning
  * Model ensembling (CatBoost / XGBoost)

---

## 🛠️ Requirements

Install the required libraries:

```bash
pip install pandas numpy scikit-learn lightgbm
```

---

## ▶️ How to Run (Google Colab Recommended)

1. Upload the following files to Colab:

   * `train.csv`
   * `test.csv`
   * `sample_submission.csv`
2. Run the notebook cells sequentially
3. A `submission.csv` file will be generated
4. Upload `submission.csv` to Kaggle for evaluation

---

## 📁 Output

* `submission.csv` – Final prediction file in Kaggle format

Example:

```csv
id,y
750000,0.8734
750001,0.2145
```

---

## 🧩 Possible Improvements

* Switch to **CatBoost** for better categorical handling
* Add feature engineering (ratios, log transforms)
* Hyperparameter optimization
* Ensemble multiple models

---

## 🏷️ Tags

* Kaggle
* Binary Classification
* Machine Learning
* LightGBM
* Tabular Data
* ROC-AUC

---

## 📚 Citation

F.A. Nina. *Binary Classification with a Bank Dataset – clone*. Kaggle, 2025.

---

## 🤝 Acknowledgements

Thanks to Kaggle and the Playground Series for providing accessible datasets to practice and improve machine learning skills.

---

## Link 
https://colab.research.google.com/drive/1tcQI0GZfmwhokce3fRs6Y6CZ0BnZ5lXo?usp=sharing

---

⭐ If you find this project useful, feel free to star the repository!
