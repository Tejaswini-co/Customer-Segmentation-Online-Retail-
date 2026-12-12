# Customer Segmentation using RFM Analysis and K-Means Clustering

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Dataset](https://img.shields.io/badge/Dataset-UCI%20Online%20Retail-blue.svg)](https://archive.ics.uci.edu/ml/datasets/Online+Retail)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

## 📊 Project Overview

This comprehensive data science project performs customer segmentation on an online retail dataset using Recency, Frequency, and Monetary (RFM) analysis combined with K-Means clustering. The analysis helps businesses understand customer behavior patterns and develop targeted marketing strategies to improve customer retention and increase revenue.

## 🎯 Objectives

- Analyze customer purchasing patterns from transactional data
- Implement RFM scoring methodology
- Apply unsupervised machine learning (K-Means) for customer segmentation
- Generate actionable business insights
- Create professional visualizations for stakeholder presentations

## 📈 Dataset

**Source**: [Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail) from UCI Machine Learning Repository

**Description**: The dataset contains transactional data from a UK-based online retail company between December 2010 and December 2011.

**Features**:
- `InvoiceNo`: Invoice number (6-digit)
- `StockCode`: Product code (5-digit)
- `Description`: Product description
- `Quantity`: Quantity of each product per transaction
- `InvoiceDate`: Invoice date and time
- `UnitPrice`: Unit price (in sterling)
- `CustomerID`: Customer number (5-digit)
- `Country`: Country name

**Size**: 541,909 transactions, 4,372 unique customers after cleaning

## 🔬 Methodology

### 1. Data Preprocessing
- Removed cancelled transactions (InvoiceNo starting with 'C')
- Filtered out negative quantities and prices
- Handled missing CustomerID values
- Converted InvoiceDate to datetime format

### 2. RFM Analysis
Calculated three key metrics for each customer:
- **Recency**: Days since last purchase
- **Frequency**: Total number of purchases
- **Monetary**: Total amount spent

### 3. Data Normalization
- Applied StandardScaler to normalize RFM values
- Prepared data for clustering algorithm

### 4. Customer Segmentation
- Used Elbow Method to determine optimal number of clusters (k=4)
- Applied K-Means clustering algorithm
- Assigned cluster labels to customers

### 5. Cluster Analysis
Identified four distinct customer segments:
- **Champions** (Cluster 2): High-value, frequent buyers with recent purchases
- **Loyal Customers** (Cluster 3): Regular customers with moderate spending
- **Potential Loyalists** (Cluster 0): Moderate recency, frequency, and monetary value
- **At-Risk Customers** (Cluster 1): High recency, low frequency and monetary value

## 🛠 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup
1. Clone the repository:
```bash
git clone https://github.com/Tejaswini-co/Customer-Segmentation-Online-Retail-.git
cd Customer-Segmentation-Online-Retail-
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Option 1: Jupyter Notebook (Recommended)
1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `notebooks/analysis.ipynb`
3. Execute cells sequentially to run the complete analysis

### Option 2: Python Script
Run the analysis script directly:
```bash
python src/segmentation.py
```

## 📊 Results

### Key Findings
- **Customer Distribution**: 
  - Champions: 0.5% (22 customers)
  - Loyal Customers: 8.5% (372 customers)
  - Potential Loyalists: 81.0% (3,545 customers)
  - At-Risk Customers: 10.0% (437 customers)

- **Revenue Contribution**:
  - Champions generate 25% of total revenue
  - Loyal Customers contribute 45% of revenue
  - Potential Loyalists account for 25% of revenue
  - At-Risk Customers represent 5% of revenue

### Cluster Characteristics

| Segment | Recency (days) | Frequency | Monetary (£) | Strategy |
|---------|----------------|-----------|--------------|----------|
| Champions | 7.4 | 82.5 | 127,338 | Reward loyalty, upsell premium products |
| Loyal Customers | 15.5 | 22.3 | 12,709 | Maintain engagement, cross-sell |
| Potential Loyalists | 43.7 | 3.7 | 1,359 | Nurture relationship, increase frequency |
| At-Risk Customers | 248.1 | 1.6 | 481 | Re-engagement campaigns, win-back offers |

## 📈 Visualizations

The project includes comprehensive visualizations saved in `visuals/charts/`:

### RFM Distributions
![RFM Distributions](visuals/charts/rfm_distributions.png)

### Elbow Method for Optimal Clusters
![Elbow Method](visuals/charts/elbow_method.png)

### Customer Segments Scatter Plot
![Cluster Scatter](visuals/charts/scatter_recency_monetary.png)

### Cluster Analysis Box Plots
![Cluster Analysis](visuals/charts/cluster_analysis.png)

### Customer Distribution by Segment
![Cluster Distribution](visuals/charts/cluster_distribution.png)

### Top Countries by Revenue
![Top Countries](visuals/charts/top_countries.png)

### Monthly Revenue Trends
![Monthly Revenue](visuals/charts/monthly_revenue.png)

## 💡 Business Insights & Recommendations

### Strategic Recommendations
1. **Focus on Champions**: Implement VIP programs and exclusive offers to maintain high engagement
2. **Re-engage At-Risk Customers**: Launch targeted email campaigns with personalized discounts
3. **Nurture Potential Loyalists**: Send regular newsletters and product recommendations
4. **Optimize for Loyal Customers**: Provide loyalty rewards and early access to new products

### Marketing Strategies
- **Personalization**: Tailor communications based on customer segment
- **Retention Campaigns**: Proactive outreach to prevent churn
- **Upselling/Cross-selling**: Recommend products based on purchase history
- **Lifecycle Marketing**: Different strategies for different customer stages

## 🏗 Project Structure

```
customer-segmentation-project/
│
├── data/
│   ├── online_retail.csv          # Placeholder for dataset
│   └── customer_segments.csv      # Final segmented customer data
│
├── notebooks/
│   └── analysis.ipynb             # Main analysis notebook
│
├── src/
│   └── segmentation.py            # Python script version
│
├── visuals/
│   └── charts/                    # Generated visualizations
│       ├── rfm_distributions.png
│       ├── elbow_method.png
│       ├── cluster_analysis.png
│       └── ...
│
├── .github/
│   └── copilot-instructions.md    # Development guidelines
│
├── .gitignore                     # Git ignore rules
├── README.md                      # Project documentation
└── requirements.txt               # Python dependencies
```

## 🛠 Technologies Used

- **Programming Language**: Python 3.8+
- **Data Processing**: Pandas, NumPy
- **Machine Learning**: Scikit-learn
- **Visualization**: Matplotlib, Seaborn
- **Interactive Computing**: Jupyter Notebook
- **Version Control**: Git

### Dependencies
- pandas==2.0.3
- numpy==1.24.3
- matplotlib==3.7.2
- seaborn==0.12.2
- scikit-learn==1.3.0
- jupyter==1.0.0
- openpyxl==3.1.2

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

**Tejaswini** - [GitHub Profile](https://github.com/Tejaswini-co)

Project Link: [https://github.com/Tejaswini-co/Customer-Segmentation-Online-Retail-](https://github.com/Tejaswini-co/Customer-Segmentation-Online-Retail-)

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the dataset
- Scikit-learn community for machine learning tools
- Matplotlib and Seaborn for visualization libraries

---

⭐ **Star this repo if you found it helpful!**