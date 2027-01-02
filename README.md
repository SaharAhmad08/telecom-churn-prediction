# telecom-churn-prediction
# 📞 ML-04: Telecom Customer Churn Prediction

📡 **Domain:** Telecommunications

## 📌 Problem Statement
Identify subscribers who may leave a service based on contract details, billing information and service usage.

## 🎯 Objectives
- Compare classification models.
- Identify and explain key churn drivers.
- Evaluate F1-score and ROC-AUC.
- Recommend customer retention actions.

## 📊 Dataset
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers, 26.5% churned.

## 🛠️ Technology Stack
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, Google Colab

## 🧠 Architecture and Workflow
```mermaid
flowchart TD
    A[Load data] --> B[EDA]
    B --> C[Preprocessing]
    C --> D[Compare 3 models]
    D --> E[Test Logistic Regression]
    E --> F[Churn drivers and retention actions]
```

## 🚀 How to Run
1. Open `notebooks/ML04_CustomerChurn.ipynb` in Google Colab.
2. Download the CSV from Kaggle and upload it to the Files panel.
3. Choose Runtime → Run all.

To run locally, use `pip install -r requirements.txt` and change the CSV path.

## 📈 Evaluation and Results
Models were compared using 5-fold cross-validation on training data.

| Model | F1 | ROC-AUC |
|---|---|---|
| Logistic Regression | 0.633 | 0.845 |
| Decision Tree | 0.602 | 0.824 |
| Random Forest | 0.636 | 0.846 |

Logistic Regression was chosen for its simplicity. **Test set:** F1 0.616, ROC-AUC 0.841, recall 0.79, precision 0.51.

## 🖼️ Screenshots
![Churn rates](results/churnrates.png)

![Tenure and charges](results/tenurecharges.png)

![Confusion matrix](results/confusionmatrix.png)

![ROC curve](results/roccurve.png)

![Churn drivers](results/churndrivers.png)

![Direction of effect](results/direction.png)

## 💡 Retention Actions
- Support new customers during their first 12 months.
- Reward moving from monthly to longer contracts.
- Review fiber optic service quality and pricing.
- Offer better-value plans to high-bill customers.
- Encourage automatic payments.

## ⚠️ Limitations
About half of flagged customers did not churn. The drivers are associations, not proven causes.

## 🔮 Future Improvements
Tune the decision threshold, try gradient boosting, and A/B test the retention actions.

## 📚 References
- Kaggle, Telco Customer Churn dataset (linked above)
- scikit-learn documentation: https://scikit-learn.org
