# Olist Brazilian E-Commerce Data Analysis

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of the Brazilian E-Commerce Public Dataset by Olist.

The objective is to analyze e-commerce business performance, understand customer purchasing behaviour, identify sales trends, evaluate customer satisfaction, and study delivery performance using Python.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow
1. Data Understanding
2. Data Cleaning and Preparation
3. Data Integration
4. Exploratory Data Analysis (EDA)
5. Business Analysis and Visualization

## Business Questions

This project addresses seven key business questions:

1. Which product categories generate the highest sales revenue?
2. What are the monthly sales trends?
3. What is the ratio of one-time and repeat customers?
4. How much do customers spend?
5. What are the most common order statuses and payment methods?
6. How satisfied are customers based on their review scores?
7. How efficiently are orders delivered?

## Key Findings

- Total item sales revenue was approximately R$13.59 million.
- Health & Beauty was the highest-revenue product category.
- November 2017 recorded the highest delivered-order item revenue.
- Approximately 97% of delivered-order customers were one-time customers.
- Average customer-level spending was approximately R$165.20.
- Credit cards accounted for approximately 73.92% of payment records.
- The average customer review score was 4.09 out of 5.
- Average actual delivery time was approximately 12.56 days.

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information about customers, orders, products, sellers, payments, reviews, and geolocation.

The original dataset is not included in this repository. Users can download it directly from Kaggle.

## Repository Structure

```text
olist-ecommerce-data-analysis/
│
├── olist_ecommerce_analysis.ipynb
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from Kaggle.
3. Extract the CSV files into the appropriate data folder.
4. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

5. Open Jupyter Notebook or JupyterLab.
6. Open the project notebook and execute the cells in sequence.

## Limitations

- This version focuses on Python-based data analysis and visualization. SQL analysis is not included.
- Missing values and data-quality anomalies were preserved where appropriate rather than filled with assumptions.
- Revenue represents item sales revenue, not business profit.
- Some early months have limited dataset coverage.

## Author

**Kartik Anand**

BTech CSE – Artificial Intelligence and Machine Learning
