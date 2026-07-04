# 🛒 SmartCart Customer Segmentation using Clustering

An end-to-end **Machine Learning** project that leverages **unsupervised learning** to segment customers based on purchasing behavior, demographics, and engagement patterns. The project helps businesses identify distinct customer groups and enables data-driven marketing strategies, personalized recommendations, and customer retention campaigns.

---

## 📌 Project Overview

SmartCart is a growing e-commerce platform with thousands of customers across multiple regions. Despite collecting rich customer data, the company relied on generic marketing campaigns, resulting in inefficient customer engagement and missed business opportunities.

This project addresses the problem by applying **K-Means** and **Agglomerative Clustering** algorithms to discover meaningful customer segments from historical transaction data.

The generated clusters can be used for:

- 🎯 Personalized marketing campaigns
- 💰 Customer value identification
- 📈 Sales optimization
- 🔄 Customer retention strategies
- 📢 Targeted promotional offers

---

## 🎯 Problem Statement

Traditional marketing approaches treat every customer similarly, regardless of their purchasing behavior or engagement level.

The objective of this project is to:

- Analyze customer demographics and purchasing patterns
- Identify hidden customer segments using clustering techniques
- Generate actionable business insights
- Support data-driven decision making for marketing teams

---

## 📊 Dataset Information

The dataset consists of **2,240 customer records** and **22 attributes**, including:

### Customer Demographics
- Year of Birth
- Education
- Marital Status
- Income
- Number of Children
- Customer Enrollment Date

### Purchase Behaviour
- Spending on Wines
- Fruits
- Meat Products
- Fish Products
- Sweet Products
- Gold Products

### Purchase Frequency
- Website Purchases
- Store Purchases
- Catalog Purchases
- Discount Purchases
- Monthly Website Visits

### Customer Engagement
- Recency
- Complaint Status

---

## 🛠️ Project Workflow

```
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Encoding & Scaling
        │
        ▼
Principal Component Analysis (PCA)
        │
        ▼
Optimal Cluster Selection
        │
        ▼
K-Means Clustering
        │
        ▼
Agglomerative Clustering
        │
        ▼
Cluster Analysis
        │
        ▼
Business Recommendations
```

---

## 🚀 Features Implemented

### Data Preprocessing

- Missing value treatment
- Outlier removal
- Date transformation
- Feature scaling
- Categorical encoding

---

### Feature Engineering

Created meaningful business features such as:

- Customer Age
- Customer Tenure
- Total Spending
- Total Children
- Simplified Education Levels
- Living Status

---

### Dimensionality Reduction

Applied **Principal Component Analysis (PCA)** to reduce feature dimensions while preserving important information.

---

### Clustering Algorithms

Implemented and compared:

- ✅ K-Means Clustering
- ✅ Agglomerative Hierarchical Clustering

---

### Cluster Evaluation

Used multiple techniques to determine the optimal number of clusters:

- Elbow Method
- Silhouette Score
- Knee Locator

---

### Data Visualization

Generated insightful visualizations including:

- Customer Spending Distribution
- Income Analysis
- PCA Cluster Visualization
- Cluster-wise Comparison
- Elbow Curve
- Silhouette Score Plot

---

## 💡 Business Insights

The clustering model identifies distinct customer groups that can be targeted differently.

Examples include:

### Premium Customers

- High income
- High spending
- Loyal customers

**Recommended Strategy**

- Exclusive memberships
- Premium offers
- VIP rewards

---

### Budget Customers

- Low spending
- Discount-oriented

**Recommended Strategy**

- Coupons
- Cashback offers
- Seasonal discounts

---

### Potential Loyalists

- Moderate spending
- Good engagement

**Recommended Strategy**

- Loyalty programs
- Personalized recommendations

---

### At-Risk Customers

- Low engagement
- Declining purchases

**Recommended Strategy**

- Retention campaigns
- Win-back offers
- Email marketing

---

## 📈 Technologies Used

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Clustering | K-Means, Agglomerative Clustering |
| Dimensionality Reduction | PCA |
| Model Evaluation | Silhouette Score, Elbow Method, KneeLocator |
| Development Environment | Jupyter Notebook |

---

## 📂 Project Structure

```
SmartCart-Clustering-System/
│
├── smartcart.ipynb
├── customer_personality.csv
├── SmartCart Clustering System.pdf
├── README.md
├── requirements.txt
├── .gitignore
│
└── images/
    ├── elbow_method.png
    ├── silhouette_score.png
    ├── pca_clusters.png
    └── spending_analysis.png
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/AniruddhaPednekar/SmartCart-Clustering-System.git
```

Move into the project directory

```bash
cd SmartCart-Clustering-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
smartcart.ipynb
```

Run all cells to reproduce the complete analysis.

---

## 📊 Results

- Successfully segmented customers into meaningful groups.
- Reduced feature complexity using PCA.
- Compared clustering techniques for better customer segmentation.
- Generated actionable marketing recommendations.
- Demonstrated how unsupervised learning can support business decision-making.

---

## 🔮 Future Improvements

- Deploy using Streamlit
- Add customer segment prediction interface
- Integrate real-time customer data
- Experiment with DBSCAN and Gaussian Mixture Models
- Automate cluster report generation

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

- Data preprocessing
- Feature engineering
- Dimensionality reduction
- Unsupervised Machine Learning
- Customer segmentation
- Business analytics
- Data visualization
- Marketing analytics

---

## 👨‍💻 Author

**Aniruddha Pednekar**

📧 aniruddhapednekar786@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/aniruddhapednekar/

💻 GitHub: https://github.com/AniruddhaPednekar

🌐 Portfolio: https://aniruddha04.lovable.app/

---

## ⭐ If you found this project useful, consider giving it a star!
