# Telco Customer Churn Prediction

Supervised classification that flags the customers of a telecom operator who are likely to cancel their subscription, so the company can contact them before they leave.

| | |
|---|---|
| **Objective** | Identify the customers of a telecom operator who are likely to leave, so that retention offers go to the right people. |
| **Result** | The chosen model flags 88 % of the customers who actually left (328 of 374 in the test set). Customers on month-to-month contracts, in their first year and on fiber optic leave the most. |
| **Tool** | Altair AI Studio (RapidMiner) 12.1 |
| **Method** | Supervised classification: Logistic Regression, Decision Tree, Random Forest, k-NN |

---

## 1. Business problem

A telecom company only learns that a customer is unhappy when that customer cancels. In the data, 1,869 of 7,043 customers (26.5 %) left. Sending a retention offer to every customer wastes money; sending none loses revenue. A model that ranks customers by their risk of leaving lets the company spend its retention budget on the customers who need it.

## 2. Data

**Telco Customer Churn** (IBM sample dataset, published on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)): 7,043 customers, 21 columns.

| Group | Columns |
|---|---|
| Customer | gender, SeniorCitizen, Partner, Dependents |
| Services | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Account | tenure (months as a customer), Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges |
| Target | **Churn** (Yes = the customer left) |

The dataset is not stored in this repository: the import process downloads it from IBM's public copy.

## 3. Data preparation

| Step | What was done | Why |
|---|---|---|
| Remove `customerID` | Column dropped | An identifier is unique to each customer and carries no pattern. |
| Missing `TotalCharges` | 11 empty values set to 0 | All 11 are new customers (tenure = 0) who have not been billed yet, so 0 is the true value. |
| Target | `Churn` set as the label, `Yes` as the positive class | Precision, recall and the ROC curve are then computed for detecting customers who leave. |
| Dummy coding | Categorical columns turned into 0/1 columns | Logistic Regression and k-NN only work with numbers. |
| Stratified 80/20 split (seed 42) | 5,634 training customers, 1,409 test customers | Both sets keep 26.5 % of customers who left; the test set plays the role of future customers. |
| Z-normalisation | Fitted on the training set, then applied to the test set | Puts tenure (0–72) and TotalCharges (up to 8,685) on the same scale without leaking test information. |
| Oversampling (training set only) | 2,644 extra copies of customers who left: 4,139 / 4,139 | A model trained on 73.5 % "No" learns to answer "No"; the test set keeps the real proportion. |

Other checks: no outliers (IQR test), no duplicated customers, and removing `gender` and `PhoneService` changed the AUC by at most 0.002, so they were kept.

## 4. Models

All four models learn from the same balanced training set and are tested on the same 1,409 customers.

| Model | Main settings |
|---|---|
| Logistic Regression | H2O defaults |
| Decision Tree | information gain, maximal depth 5, minimal leaf size 50, pruning |
| Random Forest | 300 trees, gini, maximal depth 8, minimal leaf size 20 |
| k-NN | k = 101, mixed Euclidean distance |

![AI Studio process](images/process.jpg)

## 5. Results (test set, 1,409 customers)

| Model | Flagged and left | False alarms | Missed | Accuracy | Precision | Recall | AUC |
|---|---|---|---|---|---|---|---|
| **Logistic Regression** | **328** | 372 | **46** | 70.3 % | 46.9 % | **87.7 %** | **0.846** |
| Random Forest | 283 | 267 | 91 | 74.6 % | 51.5 % | 75.7 % | 0.839 |
| k-NN | 307 | 340 | 67 | 71.1 % | 47.5 % | 82.1 % | 0.824 |
| Decision Tree | 301 | 289 | 73 | 74.3 % | 51.0 % | 80.5 % | 0.791 |

- **Recall**: share of customers who actually left that the model correctly flagged as leaving.
- **Precision**: share of flagged customers who actually left.
- **AUC**: how well the model ranks customers who leave above customers who stay (0.5 = random, 1 = perfect).

**Chosen model: Logistic Regression.** Selection rule: AUC first, then recall. A missed customer costs all of that customer's future revenue, while a false alarm only costs one retention offer. Random Forest has the best accuracy but misses 91 customers who left, against 46 for Logistic Regression. Trade-off: about half of the flagged customers would have stayed anyway.

The ROC curves below come from a 10-fold cross-validation of the four models:

![ROC comparison](images/roc_comparison.jpg)

## 6. What drives churn

The Decision Tree and the churn rates in the data point to the same groups:

![Decision tree](images/decision_tree.jpg)

| Group | Churn rate |
|---|---|
| Month-to-month contract vs two-year contract | 43 % vs 3 % |
| First year as a customer vs more than 4 years | 47 % vs 10 % |
| Fiber optic vs DSL | 42 % vs 19 % |
| Electronic check vs automatic payment | 45 % vs 15–17 % |

These rates describe past customers; they do not prove that changing a contract makes a customer stay.

## 7. Recommendations

1. **Move month-to-month customers to longer contracts** with a discount or a perk.
2. **Look after new customers** during their first year, when the risk is highest.
3. **Add Tech Support and Online Security to fiber offers**: among fiber customers, churn is 14 % with both add-ons and 55 % with neither.
4. **Encourage automatic payment** instead of electronic check.
5. **Each month**, score every customer, contact the flagged ones and test the offers on half of them (A/B test) to measure their real effect.

## 8. Repository contents

```
processes/
  01_import_data.rmp   downloads the CSV and stores it in the AI Studio repository
  02_all_models.rmp    preparation, the 4 models, evaluation and ROC comparison
images/                screenshots of the AI Studio results
```

## 9. How to run it

1. Install [Altair AI Studio](https://altair.com/altair-ai-studio) (version 12.1 or later).
2. In the Repository panel, import both `.rmp` files into `Local Repository`.
3. Run `01_import_data` once: it saves the dataset as `Local Repository/data/Telco Customer Churn`.
4. Run `02_all_models` (about 3 minutes). Five result tabs open: one performance tab per model and the ROC comparison.
