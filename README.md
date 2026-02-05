# Marketing Campaign Data Analysis with ML Modeling

A comprehensive data science project that analyzes marketing campaign data to identify customer segments using machine learning clustering techniques. This project performs customer segmentation through unsupervised learning to help businesses understand their customer base and optimize marketing strategies.

## 📋 Project Overview

This project analyzes customer data from marketing campaigns to identify distinct customer segments. Using advanced data preprocessing, dimensionality reduction (PCA), and clustering algorithms, the project groups customers into meaningful clusters based on their purchasing behavior, demographics, and engagement patterns.

## 🎯 Objectives

- **Customer Segmentation**: Identify distinct customer groups using clustering algorithms
- **Behavioral Analysis**: Understand customer purchasing patterns and preferences
- **Feature Engineering**: Create meaningful features from raw customer data
- **Data Visualization**: Generate insightful visualizations of customer clusters
- **Marketing Insights**: Provide actionable insights for targeted marketing campaigns

## 📊 Dataset

The project uses `marketing_campaign_data.csv`, which contains customer information including:

- **Demographics**: Age, Education, Marital Status, Income
- **Household Information**: Number of kids, teens, family size
- **Purchase Behavior**: Spending on wines, fruits, meat, fish, sweets, gold products
- **Engagement Metrics**: Number of web visits, purchases through different channels
- **Campaign Response**: Acceptance of various marketing campaigns
- **Customer History**: Enrollment date, recency of purchases

**Dataset Statistics:**
- Total records: 2,240 customers
- After preprocessing: 2,212 customers
- Features: 29 original features, expanded to 30 after feature engineering

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical data visualization
  - `scikit-learn` - Machine learning algorithms
    - `KMeans` - Clustering
    - `AgglomerativeClustering` - Hierarchical clustering
    - `PCA` - Dimensionality reduction
    - `StandardScaler` - Feature scaling
    - `LabelEncoder` - Categorical encoding
  - `yellowbrick` - Model visualization and diagnostics

## 📁 Project Structure

```
Marketing Campaign Data Analysis with ML Modeling/
│
├── DataScienceWithModeling.ipynb    # Main Jupyter notebook with analysis
├── marketing_campaign_data.csv      # Dataset file
├── 🛍️ Profiling The Customer Clusters.docx  # Additional documentation
└── README.md                        # This file
```

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.x installed on your system.

### Installation

1. Clone or download this repository

2. Install required packages:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn yellowbrick
```

### Running the Analysis

1. Open the Jupyter notebook:
```bash
jupyter notebook DataScienceWithModeling.ipynb
```

2. Run all cells sequentially to execute the complete analysis pipeline

## 📈 Methodology

### 1. Data Preprocessing
- **Missing Value Handling**: Removed records with missing income data
- **Outlier Removal**: Filtered customers with age > 90 or income > 600,000
- **Feature Engineering**:
  - Calculated customer age from birth year
  - Created `Spent` feature (total spending across all categories)
  - Derived `Customer_For` (days since enrollment)
  - Created `Living_With` (simplified marital status)
  - Calculated `Children`, `Family_Size`, and `Is_Parent` features
  - Categorized education levels (Undergraduate, Graduate, Postgraduate)

### 2. Data Transformation
- **Label Encoding**: Converted categorical features to numerical
- **Feature Scaling**: Standardized features using StandardScaler
- **Dimensionality Reduction**: Applied PCA to reduce features to 3 principal components

### 3. Clustering
- **Elbow Method**: Determined optimal number of clusters using KElbowVisualizer
- **Agglomerative Clustering**: Applied hierarchical clustering with 4 clusters
- **Cluster Analysis**: Analyzed customer characteristics within each cluster

### 4. Visualization
- 3D scatter plots of PCA-reduced data
- Cluster distribution visualizations
- Income vs. Spending analysis by cluster
- Promotion acceptance patterns
- Purchase behavior comparisons

## 📊 Key Insights

The analysis identifies **4 distinct customer clusters** based on:
- Income levels
- Spending patterns
- Family composition
- Campaign engagement
- Purchase channel preferences

Each cluster represents a unique customer segment with different characteristics and behaviors, enabling targeted marketing strategies.

## 📝 Features Analyzed

### Original Features
- Demographics (Age, Education, Marital Status, Income)
- Household composition (Kids, Teens)
- Product spending (Wines, Fruits, Meat, Fish, Sweets, Gold)
- Purchase channels (Web, Catalog, Store, Deals)
- Campaign responses
- Customer tenure

### Engineered Features
- `Age` - Current customer age
- `Spent` - Total spending across all product categories
- `Customer_For` - Customer loyalty/tenure
- `Living_With` - Simplified living situation
- `Children` - Total children in household
- `Family_Size` - Total family members
- `Is_Parent` - Binary parent indicator
- `Total_Promos` - Total promotions accepted

## 🔍 Analysis Workflow

1. **Data Loading & Exploration**: Load dataset and examine structure
2. **Data Cleaning**: Handle missing values and outliers
3. **Feature Engineering**: Create new meaningful features
4. **Data Transformation**: Encode and scale features
5. **Dimensionality Reduction**: Apply PCA for visualization
6. **Clustering**: Identify customer segments
7. **Visualization**: Create comprehensive visualizations
8. **Interpretation**: Analyze cluster characteristics

## 📊 Results

The clustering analysis successfully segments customers into 4 groups, each with distinct:
- Income and spending patterns
- Family structures
- Product preferences
- Campaign responsiveness
- Purchase behaviors

These insights can be used to:
- Personalize marketing campaigns
- Optimize product recommendations
- Improve customer retention strategies
- Allocate marketing budget effectively

## 🤝 Contributing

This is a personal project for data analysis and machine learning practice. Feel free to fork and modify for your own use.

## 📄 License

This project is for educational and analytical purposes.

## 👤 Author

Created as part of marketing campaign data analysis and customer segmentation work.

---

**Note**: Make sure to have the `marketing_campaign_data.csv` file in the same directory as the notebook when running the analysis.


