# Mall Customer Segmentation using K-Means Clustering

## 1. Project Overview

Mall Customer Segmentation is a Machine Learning project that uses the K-Means Clustering Algorithm to group customers based on their Annual Income and Spending Score.

The main objective is to identify different customer segments based on their purchasing behaviour. This helps businesses understand their customers, improve marketing strategies, and make better business decisions.

## 2. Project Objectives

- Analyze customer purchasing behaviour.
- Group customers based on similar characteristics.
- Identify different customer segments.
- Visualize customer clusters using data visualization.
- Predict the cluster of a new customer.
- Support business decisions through customer segmentation.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## 4. Dataset Description

The project uses the Mall Customers dataset (`Mall_Customers.csv`).

The dataset contains customer details and spending information.

| Column Name | Description |
|---|---|
| CustomerID | Unique customer identification number |
| Genre | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Score assigned based on customer spending behaviour |

## 5. Algorithm Used

### K-Means Clustering

K-Means is an Unsupervised Machine Learning algorithm used to divide data points into different groups called clusters.

It identifies similarities between customers and groups them based on their selected features.

In this project, K-Means is used to create three customer clusters based on Annual Income and Spending Score.

## 6. Data Preprocessing

- Loaded the Mall Customers dataset.
- Selected Annual Income and Spending Score as the primary features.
- Applied StandardScaler for feature standardization.
- Prepared the dataset for K-Means clustering.

## 7. Model Building

A K-Means Clustering model is developed using the selected customer features.

The model is trained with three clusters to group customers based on similarities in their income and spending behaviour.

Each customer is assigned a cluster label according to the nearest cluster centroid.

## 8. Customer Cluster Analysis

The model divides customers into three clusters.

The clusters can be analyzed to understand different customer spending patterns, such as:

- Customers with lower spending scores.
- Customers with moderate spending behaviour.
- Customers with higher spending scores.

The actual characteristics of each cluster depend on the model output and should be verified using cluster averages.

## 9. Data Visualization

A scatter plot is used to visualize the customer clusters.

- Different colors represent different customer clusters.
- Red X markers represent the cluster centroids.
- X-axis represents Annual Income.
- Y-axis represents Spending Score.

The visualization helps understand how customers are distributed across the identified groups.

## 10. New Customer Prediction

The trained K-Means model is used to predict the cluster of a new customer based on their Annual Income and Spending Score.

**New Customer Details:**
- Annual Income: 90 (thousand)
- Spending Score: 60

**Prediction Result:** Cluster 1

The model successfully assigns the new customer to Cluster 1 based on similarities with existing customer groups.

## 11. Business Applications

- **Customer Segmentation:** Identify different customer groups based on purchasing behaviour.
- **Targeted Marketing:** Create marketing campaigns for specific customer segments.
- **Customer Behaviour Analysis:** Understand customer spending patterns.
- **Personalized Offers:** Provide suitable offers based on customer segments.
- **Business Growth:** Improve customer engagement and marketing effectiveness.

## 12. Conclusion

This project demonstrates the application of the K-Means Clustering algorithm for Mall Customer Segmentation.

By analyzing customer Annual Income and Spending Score, the model successfully groups customers into three clusters based on their spending behaviour.

It also demonstrates how Machine Learning can be used to predict the cluster of a new customer.

Overall, this project provides practical knowledge of Unsupervised Machine Learning, data preprocessing, clustering, visualization, and customer behaviour analysis.

## 13. Future Enhancements

- Determine the optimal number of clusters using the Elbow Method.
- Include additional customer features such as Age and Gender.
- Develop an interactive customer segmentation dashboard.
- Generate personalized marketing recommendations.
- Integrate the model into a web application.

## 14. Project Information

- **Project Name:** Mall Customer Segmentation
- **Domain:** Machine Learning
- **Algorithm:** K-Means Clustering
- **Learning Type:** Unsupervised Learning
- **Programming Language:** Python
- **Dataset:** Mall Customers Dataset
