# Mall Customer Clustering Analysis

This repository contains a Jupyter notebook demonstrating K-means and Hierarchical Clustering techniques applied to mall customer data. The primary goal is to segment customers based on their annual income and spending scores to identify distinct groups for targeted marketing strategies and improved customer satisfaction.

## Learning Objectives

*   Find the optimal number of clusters for K-means clustering using the Elbow Method.
*   Apply the K-means clustering algorithm and evaluate its quality using metrics like the Silhouette Score.
*   Understand and visualize the relationship between customer annual income and spending score.
*   Implement agglomerative hierarchical clustering and interpret dendrograms.
*   Analyze cluster characteristics to derive business insights.

## Dataset

The dataset, `mall_customers.csv`, includes information such as CustomerID, Gender, Age, Annual Income (in thousands of dollars), and Spending Score (1-100). The analysis focuses on 'Annual Income' and 'Spending Score'.

## Methods Used

*   **Data Preprocessing:** Handling missing values, feature selection, and data scaling (MinMaxScaler).
*   **K-Means Clustering:** Applied to segment customers, with optimal 'K' determined using the Elbow Method.
*   **Hierarchical Clustering:** Explored for alternative segmentation strategies.
*   **Evaluation Metrics:** Silhouette Score and Davies-Bouldin Index were used to assess clustering quality.
*   **Visualization:** Scatter plots and bar charts were used to explore data relationships and cluster distributions.

## Usage

To replicate the analysis:
1.  Clone this repository.
2.  Open the `[notebook_name].ipynb` file in a Jupyter environment (e.g., Google Colab, JupyterLab).
3.  Run the cells sequentially to observe data loading, preprocessing, clustering, and evaluation steps.

## Requirements

*   Python 3.x
*   `pandas`
*   `scikit-learn`
*   `matplotlib`
*   `seaborn`
