# 🍽️ Zomato Restaurant Clustering using Unsupervised Machine Learning

## 📌 Project Overview

This project focuses on Restaurant Clustering using Unsupervised Machine Learning. The goal is to group restaurants into meaningful clusters based on their similarities without using any predefined target labels.

The project applies the K-Means Clustering algorithm to identify hidden patterns in restaurant data such as cost, average rating, and review count. The generated clusters provide valuable insights into restaurant segmentation, customer preferences, and pricing strategies.

---

## 🎯 Project Objectives

- Analyze the Zomato restaurant dataset.
- Perform data preprocessing and cleaning.
- Explore the dataset using Exploratory Data Analysis (EDA).
- Apply feature scaling for clustering.
- Determine the optimal number of clusters using the Elbow Method.
- Build an Unsupervised Machine Learning model using K-Means Clustering.
- Evaluate clustering performance using the Silhouette Score.
- Visualize restaurant clusters for better interpretation.

---

## 📂 Dataset

The dataset contains restaurant information collected from Zomato.

### Important Features Used

- Cost
- Average Rating
- Review Count

These features were selected to group restaurants based on their operational and customer-related characteristics.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Exploratory Data Analysis (EDA)

The following EDA steps were performed:

- Dataset Overview
- Shape of Dataset
- Data Types
- Missing Value Analysis
- Duplicate Value Check
- Statistical Summary
- Feature Distribution
- Correlation Analysis
- Data Visualization

---

## ⚙️ Data Preprocessing

The following preprocessing steps were completed:

- Removed duplicate records
- Handled missing values
- Converted required columns to numeric format
- Selected numerical features
- Applied StandardScaler for feature scaling

---

## 🤖 Machine Learning Model

This project uses K-Means Clustering, an Unsupervised Machine Learning algorithm.

### Workflow

1. Select numerical features
2. Scale the data using StandardScaler
3. Determine the optimal number of clusters using the Elbow Method
4. Train the K-Means model
5. Assign cluster labels to restaurants
6. Evaluate using Silhouette Score
7. Visualize the generated clusters

---

## 📈 Model Evaluation

Since this is an Unsupervised Learning project, traditional metrics such as Accuracy, Precision, Recall, F1-Score, and R² Score are not applicable.

Instead, the following evaluation techniques were used:

- Elbow Method
- Silhouette Score
- Cluster Visualization

---

## 📉 Visualizations

The project includes:

- Feature Distribution Plots
- Correlation Heatmap
- Elbow Curve
- Cluster Scatter Plot
- Cluster Profiling

---

## 💼 Business Applications

The clustering results can help:

- Restaurant Recommendation Systems
- Customer Segmentation
- Pricing Strategy
- Business Intelligence
- Market Analysis
- Targeted Marketing
- Restaurant Performance Analysis

---

## 🚀 Future Improvements

- Use more restaurant features for clustering
- Apply DBSCAN and Hierarchical Clustering
- Develop a restaurant recommendation system
- Deploy the project as a web application using Streamlit
- Integrate real-time restaurant data

---

## 📁 Project Structure

```text
Zomato-Restaurant-Clustering/
│
├── Zomato_Restaurant_Clustering.ipynb
├── zomato.csv
├── README.md
└── requirements.txt
```

---

## 📌 Key Learnings

Through this project, I learned:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Feature Scaling
- K-Means Clustering
- Elbow Method
- Silhouette Score
- Cluster Visualization
- Business Insight Generation
- Unsupervised Machine Learning Workflow

---

## 👨‍💻 Author

**Shrvan Kumar**

B.Tech Computer Science & Engineering

---

## ⭐ Acknowledgement

This project was developed as part of an Artificial Intelligence and Machine Learning learning journey to understand the practical implementation of Unsupervised Machine Learning using real-world restaurant data.
