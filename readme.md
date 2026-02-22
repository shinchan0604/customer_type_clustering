
# Credit Card Customer Segmentation using K-Means

## Project Overview

This project applies K-Means clustering to segment credit card customers based on their spending and payment behavior. The objective is to group similar customers together and identify distinct financial personas.

Since there is no target variable, this is an unsupervised learning problem.

## Problem Statement

The bank has behavioral data of approximately 9000 credit card customers, including purchase activity, cash advance usage, payment behavior, credit limits, and tenure. However, it does not have predefined customer categories.

The goal of this project is to cluster customers based on their financial behavior to better understand user segments.

## Dataset

Dataset used: Credit Card Dataset for Clustering.
https://www.kaggle.com/datasets/arjunbhasin2013/ccdata

Each row represents one customer and contains 18 behavioral variables such as:

* BALANCE
* PURCHASES
* CASH_ADVANCE
* PAYMENTS
* CREDIT_LIMIT
* PRCFULLPAYMENT
* TENURE

The CUST_ID column was removed as it is only an identifier.

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

## Methodology

1. Data Preprocessing

   * Removed CUST_ID
   * Handled missing values using median imputation
   * Applied log transformation to reduce skewness in monetary features
   * Scaled features using StandardScaler

2. Choosing Number of Clusters

   * Used the Elbow Method to analyze inertia
   * Used Silhouette Score to evaluate cluster separation
   * Selected K = 4 for interpretability and meaningful segmentation

3. Model Training

   * Applied K-Means clustering with 4 clusters
   * Assigned cluster labels to each customer

## Results

Four distinct customer segments were identified:

Cluster 0: Active Users
Customers with high purchase activity and frequent usage.

Cluster 1: Credit Dependent Users
Customers with high balances and frequent cash advance usage.

Cluster 2: Responsible Users
Customers who regularly pay their full balance and use credit responsibly.

Cluster 3: Emerging Users
Customers with shorter tenure and developing spending behavior.

## Conclusion

This project demonstrates how unsupervised machine learning can be used to identify meaningful customer segments in the banking sector. The identified clusters can support targeted marketing, risk assessment, and personalized financial services.

## How to Run

Download the dataset from Kaggle.
Place the dataset file in the project directory.
Open the Jupyter notebook.
Run all cells sequentially.
That’s it. That tiny section makes it look more complete on GitHub.