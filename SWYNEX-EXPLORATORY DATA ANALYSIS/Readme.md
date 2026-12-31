# SWYNEX - Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Café Sales dataset as part of Task 2 of the SWYNEX internship.

The main objective is to analyse the cleaned dataset, calculate important statistical measures, identify patterns and trends, and generate meaningful business insights using Python.

## 2. Dataset Information

**Dataset Name:** Cafe Sales Dataset

- Original Records: 10,000
- Number of Columns: 8
- Analysis Period: 2023

### Dataset Columns

1. Transaction ID
2. Item
3. Quantity
4. Price Per Unit
5. Total Spent
6. Payment Method
7. Location
8. Transaction Date

The cleaned dataset generated in Task 1 is used for this analysis.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Analysis Performed

### A. Statistical Analysis
Calculated:
- Mean
- Median
- Minimum
- Maximum
- Standard deviation
- Total sales revenue

### B. Product Analysis
Analysed product-wise sales and identified the products generating the highest revenue and the most frequently purchased product.

### C. Payment Method Analysis
Examined customer payment preferences using transaction counts.

### D. Location-wise Analysis
Compared sales performance between In-store and Takeaway transactions.

### E. Monthly Sales Analysis
Examined monthly revenue trends to identify the highest-performing month.

### F. Quantity Distribution
Analysed the number of items purchased per transaction.

## 5. Data Visualizations

The project generates five visualizations:

1. Sales by Item - Bar Chart
2. Payment Method Distribution - Pie Chart
3. Location-wise Sales - Bar Chart
4. Monthly Sales Trend - Line Chart
5. Quantity Distribution - Histogram

All generated charts are stored in the `charts` folder.

## 6. Key Insights

- Salad generated the highest product revenue.
- Juice was the most frequently purchased product.
- Digital Wallet was the most frequently used payment method.
- In-store transactions generated slightly higher revenue than Takeaway.
- June recorded the highest monthly revenue.

## 7. Project Structure

```text
SWYNEX-Exploratory-Data-Analysis/
│
├── cleaned_cafe_sales.csv
├── eda_analysis.py
├── insights.txt
├── README.md
│
├── item_sales_summary.csv
├── payment_summary.csv
├── location_sales_summary.csv
├── monthly_sales_summary.csv
│
└── charts/
    ├── sales_by_item.png
    ├── payment_methods.png
    ├── location_sales.png
    ├── daily_sales.png
    └── quantity_distribution.png
```

## 8. How to Run the Project

### Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### Step 2: Place the Dataset

Keep `cleaned_cafe_sales.csv` in the project directory.

### Step 3: Execute the Python Program

```bash
python eda_analysis.py
```

### Step 4: View Results

The program displays statistical summaries and key insights and saves charts and summary CSV files automatically.

## 9. Conclusion

This project demonstrates the practical application of Exploratory Data Analysis using Python.

Through statistical calculations, data visualization and trend analysis, useful information was extracted from the Café Sales dataset.

The project improved my understanding of data analysis techniques and how data-driven insights can support business decisions.

## 10. Internship

**Organization:** SWYNEX Technologies

**Task:** Task 2 - Exploratory Data Analysis

**Domain:** Data Analytics

**Tools:** Python, Pandas, NumPy, Matplotlib and Seaborn