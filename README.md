# 🛒 Online Retail Data Analysis Project

## 📌 Project Overview

This project focuses on analyzing an **Online Retail Dataset** obtained from the UCI Machine Learning Repository using Python libraries such as NumPy, Pandas, Matplotlib, and Seaborn.

The dataset contains information about customer transactions, products, quantities purchased, unit prices, invoice dates, and countries.

The main purpose of this project is to clean and preprocess raw retail data, perform Exploratory Data Analysis (EDA), identify sales trends, understand customer purchasing behaviour, and generate meaningful business insights.

## 🎯 Objectives

- Clean and preprocess real-world retail data.
- Perform Exploratory Data Analysis (EDA).
- Create new features for better analysis.
- Apply statistical methods to understand sales patterns.
- Visualize data using Matplotlib and Seaborn.
- Identify top-performing countries, products, and customers.
- Generate actionable business insights.

## 📂 Dataset Information

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains the following important attributes:

| Column | Description |
|---|---|
| InvoiceNo | Unique invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Date and time of purchase |
| UnitPrice | Price per unit |
| CustomerID | Unique customer identification |
| Country | Customer's country |

## 🛠️ Technologies and Libraries Used

- **Python** – Programming language
- **NumPy** – Numerical computations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **VS Code** – Development environment
- **Git & GitHub** – Version control and project hosting

## 📋 Project Implementation

### Task 1 – Data Import and Setup

- Imported the dataset using Pandas.
- Examined the dataset using `head()`, `tail()`, `shape`, and `columns`.
- Converted the InvoiceDate column into datetime format.

### Task 2 – Data Cleaning and Preprocessing

- Identified and handled missing values.
- Removed records with missing CustomerID.
- Removed duplicate records.
- Removed invalid transactions with negative quantities and invalid unit prices.

### Task 3 – Feature Engineering

Created new columns to improve the analysis:

- **TotalPrice:** Quantity × UnitPrice
- **Year:** Extracted year from InvoiceDate.
- **Month:** Extracted month from InvoiceDate.
- **Day:** Extracted day from InvoiceDate.
- **Hour:** Extracted purchase hour from InvoiceDate.
- **Customer Segment:** Categorized customers based on purchasing value.
- **Order Size:** Classified orders based on quantity.
- **Day Type:** Categorized purchases as weekdays or weekends.

### Task 4 – Exploratory Data Analysis (EDA)

- Used `describe()` to understand numerical data.
- Analyzed unique values and category frequencies.
- Used `value_counts()` and `unique()` for categorical analysis.
- Performed groupby analysis based on country, month, and product.

### Task 5 – Data Wrangling

- Aggregated sales using `groupby()`.
- Identified top customers based on purchase value.
- Identified countries with the highest sales.
- Sorted and restructured data for meaningful comparisons.

### Task 6 – Statistical Analysis

Calculated the following statistical measures:

- Mean
- Median
- Mode
- Standard Deviation
- Variance
- Percentiles

Statistical analysis was performed on Quantity, UnitPrice, and TotalPrice.

### Task 7 – Data Visualization

A minimum of eight visualizations were created to understand the dataset.

**Matplotlib Visualizations**

1. Line Chart – Monthly sales trends.
2. Bar Chart – Sales by country.
3. Histogram – Distribution of unit prices.
4. Box Plot – Distribution of transaction values.

**Seaborn Visualizations**

5. Count Plot – Distribution of transactions by country.
6. Violin Plot – Distribution of purchase quantities.
7. Heatmap – Correlation between numerical variables.
8. Pair Plot – Relationships among numerical features.

### Task 8 – Business Insights

The analysis aims to identify:

- Top-performing country based on sales.
- Best-performing month based on revenue.
- Peak purchasing time.
- Customer purchasing behaviour.
- High-value customers.
- Best-selling products.

The insights can help businesses understand customer preferences, improve sales strategies, and make data-driven decisions.

## 📁 Project Folder Structure

```text
Online-Retail-Data-Analysis/
│
├── data/
│   └── Online_Retail.xlsx
│
├── notebooks/
│   └── Online_Retail_Analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Online-Retail-Data-Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Online-Retail-Data-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Project

- Open the project folder in VS Code.
- Open the Jupyter Notebook inside the notebooks folder.
- Select the appropriate Python kernel.
- Run the notebook cells sequentially.

## 📦 Requirements

The project requires the following Python libraries:

```text
numpy
pandas
matplotlib
seaborn
openpyxl
jupyter
```

## 📊 Expected Outcomes

After completing this project, the analysis will provide:

- A cleaned and structured retail dataset.
- Better understanding of sales performance.
- Identification of important customer segments.
- Insights into product demand and purchasing patterns.
- Visual representation of retail business trends.
- Data-driven recommendations for business improvement.

## 💡 Conclusion

This project demonstrates how Python-based data analysis techniques can transform raw retail transaction data into meaningful business information.

By combining data cleaning, feature engineering, statistical analysis, and visualization, the project helps identify important sales trends, customer behaviour, and product performance.

It also provides practical experience in building an end-to-end data analysis pipeline using Python.

---

**Project Domain:** Data Science and Exploratory Data Analysis (EDA)

**Developed Using:** Python | NumPy | Pandas | Matplotlib | Seaborn

**Development Environment:** Visual Studio Code
