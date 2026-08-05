# SmartCart Customer Segmentation System

## Overview

SmartCart Customer Segmentation System is an **Unsupervised Machine Learning project** that groups customers into meaningful segments based on their purchasing behaviour, income, engagement, and loyalty-related characteristics.

## Dataset

The dataset contains **2,240 customer records and 22 attributes** covering:

* Customer demographics
* Income and household information
* Product spending
* Purchase frequency
* Website activity
* Recency
* Customer response and complaints

The dataset is not included in this repository.

## Approach

The project follows a complete Unsupervised Machine Learning workflow:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Feature scaling
* Customer clustering
* Cluster evaluation
* Customer segment profiling

### Clustering Models Used

* K-Means Clustering
* Agglomerative Clustering

Both clustering approaches were evaluated using the **Elbow Method** and **Silhouette Score**. **Agglomerative Clustering produced better results** for this dataset.

## Customer Segments

The analysis identified **4 customer segments**:

| Cluster       | Customer Profile                                                                     |
| ------------- | ------------------------------------------------------------------------------------ |
| **Cluster 0** | Moderate/low-spending partnered customers                                            |
| **Cluster 1** | High-income, high-spending partnered customers                                       |
| **Cluster 2** | Low-income, low-spending customers living alone                                      |
| **Cluster 3** | High-income, high-spending customers living alone with the highest campaign response |

**Cluster 3** had the highest campaign response rate of approximately **32%**, along with high income and high total spending.

## Tools & Technologies

Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • Jupyter Notebook

## Project Files

* `SmartCartCustomerSegmentationSystem.ipynb` — Complete analysis, preprocessing, clustering, evaluation, and customer segmentation.
* `README.md` — Project documentation.

## Conclusion

**Agglomerative Clustering performed better** than K-Means for this dataset based on the clustering evaluation. The resulting customer segments reveal meaningful differences in customer spending, purchasing behaviour, income, and campaign response.