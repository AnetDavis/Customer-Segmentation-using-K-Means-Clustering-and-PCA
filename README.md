# Customer Segmentation using K-Means Clustering and PCA

**Author:** Anet Davis  

**Registration Number:** 23BHI10146  

**Application Number:** IN26011852  

**Batch Number:** 1A  

**Email ID:** anet.23bhi10146@vitbhopal.ac.in  


## Objective

The objective of this project is to analyze mall customer data and divide customers into meaningful groups based on their age, gender, annual income, and spending behavior. K-Means Clustering is used to identify different customer segments, while Principal Component Analysis (PCA) is applied to reduce dimensions and visualize the clusters effectively in a 2D space.


## Dataset Link

- Kaggle: Mall Customer Segmentation Dataset  
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python


## Libraries Used

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `kaggle`


## Methodology

### 1. Data Exploration

- Studied customer attributes such as Age, Gender, Annual Income, and Spending Score.
- Analyzed the dataset structure and identified important features required for clustering.


### 2. Data Preprocessing

- Checked and confirmed that the dataset contains no missing values.
- Removed the `CustomerID` column as it does not contribute to customer behavior analysis.
- Converted the categorical `Gender` feature into numerical form using binary encoding.
- Applied feature scaling using `StandardScaler` to normalize the input features before clustering.


### 3. Model Building

- Used the Elbow Method to determine the optimal number of clusters.
- Selected **K = 5** as the best number of customer segments.
- Implemented the K-Means clustering algorithm to classify customers into different groups.
- Applied PCA with 2 components to reduce feature dimensions and visualize the clusters.


### 4. Data Visualization

The project includes visualizations such as:

- Elbow Curve to find optimal clusters.
- Distribution of customers in different segments.
- PCA-based 2D visualization of customer clusters.


## Results

- **Optimal Number of Clusters:** 5 customer segments were identified.

- **PCA Variance Explained:**
  - Principal Component 1: 33.69%
  - Principal Component 2: 26.23%
  - Total Variance Explained: **59.92%**

### Customer Segments Identified:

1. **High Income - High Spending Customers**
   - Valuable customers suitable for premium offers and loyalty programs.

2. **High Income - Low Spending Customers**
   - Customers with potential to increase engagement through targeted marketing.

3. **Low Income - High Spending Customers**
   - Customers who spend more despite lower income levels.

4. **Low Income - Low Spending Customers**
   - Budget-conscious customers with limited purchasing behavior.

5. **Average Income - Moderate Spending Customers**
   - Represents the regular customer group with balanced spending patterns.


## Conclusion

This project demonstrates how K-Means Clustering can be used for effective customer segmentation by identifying hidden patterns in customer behavior. PCA helps in reducing data complexity and provides better visualization of clusters. The generated customer groups can help businesses design personalized marketing strategies and improve customer engagement.

Although K-Means works efficiently for clustering, it assumes clusters have similar shapes and may not perform equally well on complex datasets. PCA helps overcome visualization challenges by transforming high-dimensional data into a simpler representation.
