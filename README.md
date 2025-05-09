# 🛒 Supermarket Data Mining Project

## 📌 Overview

This project applies **data mining techniques** to a supermarket dataset in order to uncover patterns and insights. We use **clustering methods** to group similar data points and evaluate the quality of these clusters using **silhouette scores**.  
The main goal is to explore the structure of the data and find useful groupings of customers or products.

---

## 🎯 Objectives

- Understand the structure and requirements of the data.
- Preprocess and normalize the dataset.
- Apply multiple clustering techniques.
- Compare the performance using evaluation metrics.
- Visualize the results to better understand the insights.

---

## 🧮 Dataset

The dataset represents **supermarket-related** metrics such as:

- `Wages $m`
- `GrossProfit`
- And other relevant financial and operational indicators.

---

## ⚙️ Steps & Methodology

### 1. Understanding the Data

- Identified the key features.
- Set clear project objectives and success criteria.

### 2. Data Collection & Preprocessing

- Normalized data using `MinMaxScaler`.
- Cleaned the dataset and handled missing values if any.

### 3. Splitting the Data

> In clustering, we don’t split into train/test sets because it’s an **unsupervised** learning task.

### 4. Clustering Techniques Applied

- ✅ **K-Medoids Clustering** with K = 2, 3, and 4.
- ✅ **Hierarchical Clustering** using average linkage.

### 5. Evaluation Metric

- **Silhouette Score** used to evaluate clustering quality.
- Score closer to **1.0** means better cohesion and separation.

### 6. Visualizations

- 📈 Histogram, Boxplot, Scatterplot using `Matplotlib` and `Seaborn`.
- 📊 Dendrogram for hierarchical clustering interpretation.

---

## 📊 Evaluation Results

### K-Medoids Clustering

| K Value | Silhouette Score       |
|--------:|------------------------|
| 2       | **0.6039 ✅**           |
| 3       | 0.5525                 |
| 4       | 0.5349                 |

✅ **Best performance achieved when K = 2**

### Hierarchical Clustering

- Silhouette Score: **0.5594**
- Dendrogram analysis led to choosing **3 clusters**

---

## 📉 Visualizations

- **Dendrogram** used to identify optimal number of clusters.
- **Scatter Plot** to visualize clusters in 2D (`Wages $m` vs `GrossProfit`).
- **Boxplots & Histograms** to understand variable distributions.

---

## 🔍 Key Insights

- **K-Medoids with K=2** gave the best clustering based on silhouette score.
- **Hierarchical Clustering** showed reasonable grouping with 3 clusters.
- Visualizations helped uncover patterns like:
  - High-profit vs. low-wage branches
  - Grouping similar performance branches together

---

## 🛠️ Technologies Used

- Python 3.x
- [Pandas](https://pandas.pydata.org/)
- [Scikit-learn](https://scikit-learn.org/)
- [Scipy](https://scipy.org/)
- [Matplotlib](https://matplotlib.org/)
- [Seaborn](https://seaborn.pydata.org/)

---

## 📁 Project Structure

```plaintext
supermarket-data-mining/
│
├── data/
│   └── supermarket_dataset.csv         # Main dataset
│
├── notebooks/
│   └── clustering_analysis.ipynb       # All analysis and clustering logic
│
├── plots/
│   ├── dendrogram.png                  # Hierarchical dendrogram
│   ├── scatter_kmedoids.png            # K-Medoids clustering plot
│   └── scatter_hierarchical.png        # Hierarchical clustering plot
│
├── results/
│   └── evaluation.txt                  # Summary of silhouette scores
│
├── README.md                           # Project documentation (this file)
└── requirements.txt                    # List of Python dependencies
