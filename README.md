# 🐍 Customer Data Analysis for Business Insights

## 📌 Project Overview

This project uses Python and Pandas to analyze customer demographics and transaction behavior for a retail business. The objective is to understand purchasing patterns, identify valuable customer groups, evaluate customer engagement, and generate actionable business insights.

The analysis applies **RFM (Recency, Frequency, Monetary) Analysis** to segment customers based on their purchasing behavior and support data-driven marketing and customer retention strategies.

## 🎯 Project Objectives

- Clean and prepare customer demographic and transaction data.
- Explore customer purchasing behavior.
- Perform RFM analysis and scoring.
- Identify meaningful customer segments.
- Analyze revenue contribution across customer segments.
- Apply Pareto analysis to understand revenue distribution.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Interactive analysis environment

## 📂 Dataset Description

The project uses two synthetic datasets:

| Dataset | Records | Description |
|---|---:|---|
| Customer Master Data | 1,000 | Customer demographics and registration details |
| Customer Transactions | 23,050 | Customer transaction dates and purchase amounts |

### Customer Master Data
Includes CustomerID, Name, Email, Gender, Age, City, MaritalStatus, NumChildren, and JoinDate.

### Customer Transactions
Includes CustomerID, TransactionDate, and TransactionAmount.

## 🔍 Project Workflow

1. **Data Loading:** Imported both CSV datasets using Pandas.
2. **Data Cleaning:** Converted date columns into datetime format and checked missing values and duplicate records.
3. **Data Validation:** Validated customer IDs against the master dataset.
4. **Data Merging:** Combined customer demographics and transaction records using CustomerID.
5. **RFM Analysis:** Calculated Recency, Frequency, and Monetary values for each customer.
6. **RFM Scoring:** Assigned customer scores using quintile-based scoring.
7. **Customer Segmentation:** Classified customers into seven business-focused segments.
8. **Data Visualization:** Explored segment distribution, revenue contribution, customer engagement, and revenue concentration.

## 📊 Customer Segmentation

The analysis identifies seven customer segments:

| Customer Segment | Business Interpretation |
|---|---|
| Champions | Recent, frequent, and high-spending customers |
| Loyal Customers | Frequent and engaged customers |
| Potential Loyalists | Recent customers with opportunities to become loyal |
| At Risk | Previously active customers showing declining engagement |
| Lost | Inactive customers with low engagement and spending |
| Big Spenders | Customers with high monetary value |
| Regular Customers | Customers with moderate purchasing behavior |

## 📈 Key Business Insights

### 1. Customer Distribution

- Regular Customers form the largest segment with 246 customers.
- Loyal Customers account for 206 customers.
- Potential Loyalists represent 167 customers.
- At Risk customers account for 146 customers.
- Champions represent 131 customers.
- Lost customers account for 73 customers.
- Big Spenders represent 31 customers.

### 2. Revenue Contribution

- Loyal Customers generate the highest revenue at approximately **₹5.49 million (23.8%)**.
- Regular Customers contribute approximately **₹4.42 million (19.2%)**.
- Champions contribute approximately **₹3.83 million (16.6%)**.
- Potential Loyalists contribute approximately **₹3.62 million (15.7%)**.
- At Risk customers contribute approximately **₹3.60 million (15.6%)**.

### 3. Customer Engagement

Champions and Loyal Customers demonstrate strong purchasing engagement, while At Risk and Lost customers show signs of declining activity.

### 4. Pareto Analysis

The analysis indicates that the top 20% of customers contribute approximately **27.2% of total revenue**, suggesting that revenue is distributed across a broader customer base rather than concentrated among a small group.

## 📊 Project Visualizations

### 1. Customer Segment Distribution
![Customer Segments](Visualizations/customer_segments.png)

### 2. Revenue Contribution by Segment
![Revenue by Segment](Visualizations/revenue_by_segment.png)

### 3. Recency vs. Monetary Analysis
![Recency vs Monetary](Visualizations/recency_vs_monetary.png)

### 4. Pareto Analysis
![Pareto Analysis](Visualizations/pareto_analysis.png)

## 💡 Business Recommendations

- **Improve Customer Retention:** Target At Risk customers through personalized offers and re-engagement campaigns.
- **Reward High-Value Customers:** Introduce exclusive benefits and loyalty programs for Champions and Loyal Customers.
- **Convert Potential Loyalists:** Encourage repeat purchases through targeted promotions.
- **Recover Lost Customers:** Develop win-back campaigns to reactivate inactive customers.
- **Increase Customer Value:** Focus on improving purchase frequency and average customer spending.

## 📁 Repository Structure

- 📂 [Dataset](Dataset/)
  - [Customer_Master_Data.csv](Dataset/Customer_Master_Data.csv)
  - [Customer_Transactions.csv](Dataset/Customer_Transactions.csv)

- 📂 [Notebook](Notebook/)
  - [Jupyter Notebook](Notebook/Customer%20Data%20Analysis%20for%20Business%20Insights.ipynb)
  - [HTML Report](Notebook/Customer%20Data%20Analysis%20for%20Business%20Insights.html)

- 📂 [Visualizations](Visualizations/)
  - [Customer Segments](Visualizations/customer_segments.png)
  - [Revenue by Segment](Visualizations/revenue_by_segment.png)
  - [Recency vs Monetary](Visualizations/recency_vs_monetary.png)
  - [Pareto Analysis](Visualizations/pareto_analysis.png)

- 📝[Requirements.txt](requirements.txt)
```

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/Dibakar-Sabar-Analytics/Python-Customer-Data-Analysis.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Python-Customer-Data-Analysis
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the notebook inside the `Notebook` folder.

**Note:** Update the CSV file paths in the notebook to match the repository's `Dataset` folder before running it locally.

## 📌 Project Conclusion

This project demonstrates how Python-based data analysis and RFM segmentation can help businesses understand customer purchasing behavior and identify opportunities for customer retention and revenue growth.

The findings highlight the importance of maintaining loyal customers, engaging high-value customers, and developing targeted strategies for customers showing declining engagement.

---

## 👨‍💻 Author

**Dibakar Sabar**

Aspiring Data Analyst | Python | SQL | Power BI | Tableau | Excel

[GitHub Profile](https://github.com/Dibakar-Sabar-Analytics)
