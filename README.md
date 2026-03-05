# Customer Segmentation using RFM Analysis and K-Means Clustering

## Project Overview
This project analyzes customer purchasing behavior from an online retail dataset and segments customers into different groups based on Recency, Frequency, and Monetary (RFM) value. The goal is to help businesses target marketing strategies effectively.

## Dataset Description
The dataset used is the Online Retail dataset, which contains transactional data from an online retail store. Key columns include:
- InvoiceNo: Invoice number
- StockCode: Product code
- Description: Product description
- Quantity: Quantity purchased
- InvoiceDate: Date of invoice
- UnitPrice: Unit price
- CustomerID: Customer identifier
- Country: Country of customer

## Methodology
1. **Data Cleaning**: Remove missing values, cancelled invoices, and invalid entries.
2. **Feature Engineering**: Calculate RFM metrics for each customer.
3. **Exploratory Data Analysis**: Visualize distributions and trends.
4. **Data Normalization**: Scale RFM values.
5. **Customer Segmentation**: Apply K-Means clustering.
6. **Cluster Analysis**: Interpret business meaning of clusters.
7. **Data Visualization**: Create professional charts.
8. **Business Insights**: Generate recommendations.

## Visualizations
- RFM distributions
- Revenue trends
- Elbow method plot
- Cluster scatter plots
- Heatmaps and distribution charts

## Customer Segmentation Insights
- Identify high-value loyal customers
- Detect at-risk customers
- Segment frequent shoppers and new customers

## Business Recommendations
- Target marketing offers to high-value segments
- Retention strategies for at-risk customers
- Personalized promotions based on segments

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run the notebook: `jupyter notebook notebooks/analysis.ipynb`
3. Execute the cells to perform the analysis.