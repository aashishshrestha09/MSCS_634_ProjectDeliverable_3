# MSCS 634 - Project Deliverable 3: Classification, Clustering, and Pattern Mining

**Course:** MSCS 634 - Advanced Big Data and Data Mining (Spring 2026)  
**Institution:** University of the Cumberlands  
**Date:** February 14, 2026  
**Team Members:** Mazen Abdul Rahman Mohammed · Aashish Shrestha · Mahesh Gaire

---

## Overview

This repository contains **Deliverable 3** of the MSCS-634 course project. Building on the data cleaning and exploratory analysis performed in [Deliverable 1](https://github.com/aashishshrestha09/MSCS_634_ProjectDeliverable_1) and the regression modeling and performance evaluation in [Deliverable 2](https://github.com/aashishshrestha09/MSCS_634_ProjectDeliverable_2), we apply classification, clustering, and association rule mining techniques to the **UCI Online Retail** dataset to extract actionable business insights.

### Dataset

The [Online Retail dataset](https://archive.ics.uci.edu/ml/datasets/online+retail) contains **541,909** transaction records from a UK-based online retailer (Dec 2010 – Dec 2011), with attributes including `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, and `Country`.

---

## Key Insights

### 1. Classification - Predicting High-Value Customers

We developed two classification models to predict whether a customer will be **high-value in the future** based on historical RFM+ features (Recency, Frequency, Monetary, Average Order Value, Number of Unique Products, Average Quantity). A temporal split was used where features are derived from the first 10 months of data and the target label is based on spending in the final 2 months, preventing data leakage and simulating real-world deployment.

| Model                                  | Accuracy | F1 Score | AUC-ROC |
| -------------------------------------- | -------- | -------- | ------- |
| Decision Tree (Baseline)               | 0.7293   | 0.4881   | 0.6518  |
| Decision Tree (Tuned via GridSearchCV) | 0.7798   | 0.5602   | 0.7575  |
| k-NN (k=5)                             | 0.7952   | 0.5409   | 0.7523  |

**Key finding:** Hyperparameter tuning improved the Decision Tree's accuracy by **+5.1%**, F1 score by **+14.8%**, and AUC-ROC by **+16.2%**. The tuned tree (max_depth=15, max_features=sqrt, min_samples_leaf=10) found the best balance between complexity and generalization. The most important features for predicting future customer value were **Monetary** (historical total spend) and **NumUniqueProducts** (product diversity), which aligns with business intuition: customers who spend more on a wider range of products are more likely to remain high-value.

### 2. Clustering - Customer Segmentation with K-Means

K-Means clustering on RFM features segmented **3,564 customers** into 4 distinct groups. The optimal number of clusters was determined using the **Elbow Method** and **Silhouette Analysis** (silhouette score = 0.54 at k=4).

Identified customer segments:

| Cluster | Size          | Recency  | Frequency   | Monetary | Segment Label                                         |
| ------- | ------------- | -------- | ----------- | -------- | ----------------------------------------------------- |
| 0       | 1,157 (32.5%) | 200 days | 1.4 orders  | £468     | [Inactive] Hibernating - lapsed, low-spend            |
| 1       | 2,310 (64.8%) | 43 days  | 3.6 orders  | £1,381   | [Premium] Core Customers - recent, moderate spend     |
| 2       | 6 (0.2%)      | 10 days  | 49.7 orders | £138,538 | [Premium] VIP Champions - ultra-high value            |
| 3       | 91 (2.6%)     | 20 days  | 26.8 orders | £16,070  | [Premium] High-Value Loyalists - frequent, high spend |

### 3. Association Rule Mining - Co-Purchase Patterns

The **Apriori algorithm** was applied to UK transactions to discover meaningful co-purchase patterns. Rules with high **lift** values indicate product pairs purchased together far more often than random chance.

**Business applications:**

- **Product bundling:** Bundle frequently co-purchased items for discounts
- **Cross-selling:** "Customers who bought X also bought Y" recommendations
- **Store layout:** Place associated products near each other
- **Inventory management:** Stock associated products together

---

## Practical Relevance and Real-World Applications

| Analysis              | Application                                    | Business Impact                                                |
| --------------------- | ---------------------------------------------- | -------------------------------------------------------------- |
| **Classification**    | Predict which customers will become high-value | Targeted acquisition, prioritized customer service             |
| **Clustering**        | Segment customers for personalized engagement  | Tailored email campaigns, loyalty tiers, churn prevention      |
| **Association Rules** | Identify co-purchase patterns                  | Product bundling, "Frequently Bought Together" recommendations |

### Industry Applications

- **E-commerce:** Personalized product recommendations and dynamic pricing based on customer segments
- **Marketing:** Differentiated campaign strategies for each customer cluster
- **Supply Chain:** Demand forecasting informed by co-purchase patterns and customer value predictions
- **Customer Success:** Early identification of at-risk high-value customers for proactive retention

---

## Challenges Encountered and Solutions

| Challenge                                  | Solution                                                                                                                           |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Data leakage risk in classification**    | Used a temporal train/label split (features from first 10 months, target from last 2 months) to simulate real-world prediction     |
| **Class imbalance (26.5% high-value)**     | Used stratified train/test split and F1 score (instead of accuracy alone) as the primary tuning metric                             |
| **High dimensionality in basket analysis** | Filtered to UK-only transactions and products with ≥2% frequency to make Apriori computationally feasible                          |
| **Feature scale differences**              | Applied `StandardScaler` before k-NN (distance-based) and K-Means (centroid-based)                                                 |
| **Choosing optimal k for clustering**      | Combined Elbow Method (inertia) and Silhouette Analysis; selected k=4 for actionable business segments                             |
| **Decision Tree overfitting**              | GridSearchCV with 576 parameter combinations and 5-fold CV; regularization via `max_depth`, `min_samples_leaf`, and `max_features` |
| **Defining "high-value" customer**         | Used median future spend as threshold; temporal split ensures the label represents genuine future behavior                         |
| **Sparse basket matrix (99.5% zeros)**     | Binary encoding and minimum support filtering reduced noise and computation time                                                   |

---

## Repository Structure

```
MSCS_634_ProjectDeliverable_3/
├── OnlineRetail.ipynb      # Jupyter Notebook with all code, visualizations, and analysis
├── README.md                # This file - project summary and insights
├── requirements.txt         # Python package dependencies
└── .gitignore               # Git ignore rules
```

> **Note:** The `OnlineRetail.csv` dataset is not included in the repository due to its size. Download it from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/online+retail) and place it in the project root before running the notebook.

---

## How to Run

1. **Clone the repository:**

   ```bash
   git clone https://github.com/aashishshrestha09/MSCS_634_ProjectDeliverable_3.git
   cd MSCS_634_ProjectDeliverable_3
   ```

2. **Create a virtual environment and install dependencies:**

   ```bash
   python -m venv venv
   source venv/bin/activate  # macOS/Linux
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook:**

   ```bash
   jupyter notebook OnlineRetail.ipynb
   ```

4. **Run all cells** sequentially from top to bottom.

---

## Technologies Used

- **Python 3.12:** Core programming language
- **pandas / NumPy:** Data manipulation and numerical computation
- **Matplotlib / Seaborn:** Data visualization
- **scikit-learn:** Classification (Decision Tree, k-NN), clustering (K-Means), preprocessing, evaluation metrics
- **mlxtend:** Association rule mining (Apriori algorithm)

---

## References

- UCI Machine Learning Repository - [Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/online+retail)
- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. _JMLR_, 12, 2825–2830.
- Raschka, S. (2018). MLxtend: Providing machine learning and data science utilities. _JOSS_, 3(24), 638.
