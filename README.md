# oibsip-dataanalytics-l1-task1-retailsalesEDA-snehaR
Oasis Infobyte Internship (OIBSIP) - Data Analytics track: EDA, segmentation, data cleaning and ML projects by Sneha R

# EDA on Retail Sales Data

**Internship:** Oasis Infobyte (OIBSIP) | **Track:** Data Analytics | **Level 1, Task 1**
**Author:** Sneha R

## Objective
Exploratory data analysis of retail sales data to uncover sales trends,
customer behaviour patterns and actionable business recommendations.

## Dataset
- Source: Kaggle "Retail Sales Dataset" ([add your Kaggle link here])
- Size: 1,000 rows x 9 columns (Jan 2023 to Jan 2024), no nulls or duplicates
- Columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category,
  Quantity, Price per Unit, Total Amount

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook (Google Colab)

## What I Did
- Data inspection (shape, dtypes, nulls, duplicates) and date conversion
- Descriptive statistics (mean, median, mode, std)
- Monthly and quarterly sales trends (excluded a one-day January 2024 stub)
- Customer demographics: age groups and gender split
- Best-selling categories by units and revenue by category
- Correlation heatmap
- Extra analysis: average order value by age group and category

## Key Findings
1. Sales are seasonal: peak in May (53,150) and Q4 (126,190); lowest in
   September (23,620) and Q3 (96,045).
2. Customers are spread across ages (45-54 is the largest group, under-25 the
   smallest) and split 51% female / 49% male.
3. Electronics earns the most revenue (156,905); Clothing sells the most units
   (894). Age does not predict spend overall (correlation about -0.06), but the
   best category differs by age group.
4. Spending is right-skewed: median order about 135 vs. mean about 455.

## Recommendations
1. Stock up before May and Q4, and run a promotion in September.
2. Promote Beauty to ages 35-44, Clothing to 25-34 and Electronics to 55+,
   where average order values are highest.
3. Target the under-25 segment, which has the lowest transactions and revenue.

## Limitations
One year of data, only 3 product categories and no product names, so a true
top-10 product analysis was not possible.

## How to Run
1. Open `sneha_DataAnalytics_L1_Task1_EDA.ipynb` in Jupyter or Google Colab
2. Keep `retail_sales_dataset.csv` in the same folder
3. Run all cells

OIBSIP/
└── DataAnalytics-L1-EDARetailSales/
    ├── sneha_DataAnalytics_L1_Task1_EDA.ipynb
    ├── retail_sales_dataset.csv
    ├── README.md
    └── screenshots/
        ├── monthly_sales.png
        ├── quarterly_sales.png
        ├── demographics.png
        ├── category_revenue.png
        └── aov_heatmap.png

## Demo Video
[Add your LinkedIn post link here]
