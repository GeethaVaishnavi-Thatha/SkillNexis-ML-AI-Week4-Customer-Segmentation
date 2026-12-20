# SkillNexis-ML-AI-Week4-Customer-Segmentation
# Customer Segmentation Using K-Means Clustering

## Project Overview
This project focuses on customer segmentation using the K-Means Clustering algorithm. It groups mall customers based on their age, annual income, and spending score to identify different customer behaviour patterns.

## Internship
**Program:** Skill Nexis – ML & AI Foundation Internship  
**Week:** 4 – Major Project (Capstone Project)  
**Domain:** Machine Learning – Unsupervised Learning

## Dataset
**Mall Customer Segmentation Dataset**

The dataset contains the following features:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

Dataset source: [Kaggle – Customer Segmentation Tutorial](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Data loading and exploration
2. Data cleaning and duplicate checking
3. Exploratory data visualization
4. Feature selection
5. Feature scaling using StandardScaler
6. Optimal cluster selection using the Elbow Method
7. Customer clustering using K-Means
8. Dimensionality reduction using PCA
9. Cluster evaluation using Silhouette Score
10. Customer group analysis and visualization
11. Model saving and testing

## Customer Segmentation
Customers are grouped into five K-Means clusters. Based on their average spending scores, the clusters are further described using three spending categories:
- Low Spenders
- Medium Spenders
- High Spenders

These categories represent relative spending patterns among the identified clusters.

## Project Outputs
- Age distribution graph
- Annual income distribution graph
- Spending score distribution graph
- Elbow method graph
- Customer segmentation visualization
- Customer group distribution graph
- Saved K-Means model, scaler, and PCA model

## Learning Outcomes
- Understanding unsupervised machine learning
- Implementing K-Means clustering
- Applying feature scaling
- Understanding PCA
- Evaluating clustering performance
- Visualizing and interpreting customer segments
- Saving and loading machine learning models

## Conclusion
This project demonstrates how machine learning can be used to identify customer groups based on their characteristics and spending behaviour. The results can help businesses better understand customers and support data-driven marketing decisions.
