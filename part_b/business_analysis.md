# RACHIT JAIN (BITSoM_BA_2511718)

## Business Case Analysis

### B1. Problem Formulation

#### (a) Machine Learning Problem Definition

The objective is to predict the number of items sold for each store under different promotional strategies. Therefore, the **target variable** is `items_sold`.

The **input features** include:

* Store attributes: store_size, location_type, competition_density
* Promotion details: promotion_type
* Temporal factors: month, weekend flag, festival flag
* Customer behavior indicators: footfall, past sales trends

This is a **supervised learning regression problem** because the goal is to predict a continuous numerical value (items sold). Regression is appropriate as the output is not categorical but quantitative, and the business wants to maximise this value.

---

### (b) Why Items Sold is Better than Revenue

Using total revenue can be misleading because it is influenced by price variations, discounts, and product mix. For example, a promotion may increase revenue due to higher prices but not necessarily increase the number of items sold.

In contrast, **items sold (sales volume)** directly reflects customer demand and promotion effectiveness. It provides a more stable and comparable metric across stores and time periods.

This illustrates a key principle in machine learning:
**The target variable must align closely with the business objective and should not be distorted by external or confounding factors.**

---

### (c) Alternative Modelling Strategy

Instead of using a single global model, a better approach is a **segmented or hierarchical modelling strategy**.

For example:

* Train separate models for urban, semi-urban, and rural stores
* OR include interaction features between store type and promotions

This approach accounts for the fact that customer behavior and promotion effectiveness vary significantly across locations. It improves model accuracy and produces more relevant recommendations.

---

## B2. Data and EDA Strategy

### (a) Data Joining and Dataset Design

The four tables (transactions, store attributes, promotion details, and calendar) would be joined using common keys such as `store_id` and `transaction_date`.

The **final dataset grain** should be:
👉 **One row per store per month**

Aggregations required:

* Total items sold per store per month
* Average basket size
* Total transactions
* Promotion applied during that month
* Calendar features (weekend/festival flags)

This ensures the dataset aligns with the business decision frequency (monthly planning).

---

### (b) EDA Strategy

1. **Promotion vs Items Sold (Bar Plot)**
   To compare average sales across different promotions.
   → Helps identify which promotions perform best overall.

2. **Time Series Trend (Line Plot)**
   Plot items sold over time for each store.
   → Detect seasonality, trends, and anomalies.

3. **Correlation Heatmap**
   To identify relationships between numerical variables.
   → Helps in feature selection and removing redundant variables.

4. **Boxplots by Store Type / Location**
   To compare performance across urban, semi-urban, and rural stores.
   → Helps decide whether segmentation is needed.

These analyses guide feature engineering, model selection, and handling of store-level variations.

---

### (c) Handling Promotion Imbalance

Since 80% of data has no promotion, the model may become biased toward predicting outcomes for non-promotion scenarios.

To address this:

* Use **stratified sampling or balanced datasets**
* Apply **feature weighting or resampling techniques**
* Ensure promotions are properly represented during training

This ensures the model learns meaningful patterns for all promotion types.

---

## B3. Model Evaluation and Deployment

### (a) Train-Test Split and Metrics

Since the data is time-based, a **temporal split** should be used:

* Train on earlier data (e.g., first 2.5 years)
* Test on the most recent months

A random split is inappropriate because it introduces **data leakage**, where future information influences past predictions.

Evaluation metrics:

* **RMSE (Root Mean Squared Error):** Penalizes large errors, useful for understanding major prediction mistakes
* **MAE (Mean Absolute Error):** Measures average error, easy to interpret in business terms

Lower values indicate better performance. RMSE is useful for risk-sensitive decisions, while MAE provides general accuracy.

---

### (b) Explaining Model Recommendations

Feature importance can be used to understand why different promotions are recommended for the same store in different months.

For example:

* In December, features like **festival flag, high demand, and seasonal trends** may drive the recommendation of Loyalty Points Bonus
* In March, **lower demand or competition factors** may favor Flat Discount

By analyzing feature importance and input values, we can clearly explain how seasonal and contextual factors influence the model’s decisions.

---

### (c) Deployment Process

1. **Model Saving**
   Save the trained pipeline using joblib or pickle.

2. **Monthly Data Preparation**
   Collect new data for each store, apply the same preprocessing pipeline, and generate predictions.

3. **Prediction Generation**
   The model outputs expected items sold for each promotion option, and the best promotion is selected.

4. **Monitoring**
   Track model performance using RMSE/MAE over time.
   Monitor for data drift (changes in input patterns).

5. **Retraining Strategy**
   Retrain the model periodically (e.g., quarterly) or when performance drops significantly.

This ensures the model remains accurate and continues to provide reliable business recommendations.

---

## Conclusion

This analysis demonstrates how machine learning can optimize promotion strategies by predicting sales outcomes. By combining proper problem formulation, structured data preparation, and robust evaluation, the business can make data-driven decisions that maximize sales and improve marketing effectiveness.
