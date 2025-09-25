# Banking Analytics Project

A comprehensive banking data analysis project that explores customer demographics, financial behaviors, and banking relationships through exploratory data analysis (EDA) and interactive dashboards.

## 📊 Project Overview

This project analyzes banking customer data to uncover insights about:
- Customer demographics and segmentation
- Financial product usage patterns
- Income distribution and wealth accumulation
- Risk assessment and loyalty classification
- Banking relationship management

## 🗂️ Project Structure

```
Banking_Main_Project/
├── README.md                          # Project documentation
├── BankEDA.ipynb                     # Jupyter notebook with exploratory data analysis
├── Banking Dashboard (2025).pbix     # Power BI dashboard file
├── Banking-Dashboard.pdf             # Dashboard export/documentation
├── Data/
│   ├── Banking.csv                   # Main banking dataset (3,000+ records)
│   └── datasets/
│       ├── banking-clients.csv       # Client information
│       ├── banking-realtionships.csv # Banking relationships data
│       ├── gender.csv               # Gender reference data
│       └── investment-advisiors.csv  # Investment advisor reference data
└── DashBoard Images/                 # Dashboard screenshots and images
```

## 📈 Dataset Description

### Main Dataset (Banking.csv)
The primary dataset contains **3,000+ banking customer records** with 25 features:

#### Customer Demographics
- **Client ID**: Unique customer identifier
- **Name**: Customer name
- **Age**: Customer age
- **Nationality**: Customer nationality (American, European, African, Asian)
- **Gender ID**: Gender reference (linked to gender.csv)
- **Location ID**: Geographic location identifier

#### Banking Information
- **Joined Bank**: Date when customer joined the bank
- **Banking Contact**: Assigned banking representative
- **Fee Structure**: Fee tier (High, Mid, Low)
- **Loyalty Classification**: Customer loyalty tier (Jade, Gold, Silver, Platinum)
- **Investment Advisor ID**: Assigned investment advisor (linked to investment-advisiors.csv)

#### Financial Data
- **Estimated Income**: Annual income estimate
- **Superannuation Savings**: Retirement savings
- **Credit Cards**: Number of credit cards
- **Credit Card Balance**: Outstanding credit card debt
- **Bank Loans**: Total loan amounts
- **Bank Deposits**: Total deposits
- **Checking Accounts**: Checking account balances
- **Saving Accounts**: Savings account balances
- **Foreign Currency Account**: Foreign currency holdings
- **Business Lending**: Business loan amounts
- **Properties Owned**: Number of properties owned
- **Risk Weighting**: Risk assessment score

### Reference Datasets
- **gender.csv**: Gender lookup table (Male/Female)
- **investment-advisiors.csv**: Investment advisor directory (22 advisors)
- **banking-relationships.csv**: Additional relationship data

## 🔍 Analysis Highlights

The EDA notebook (`BankEDA.ipynb`) includes:

### Data Exploration
- Dataset overview and structure analysis
- Missing value assessment
- Data quality checks
- Statistical summaries

### Customer Segmentation
- Income band analysis and categorization
- Age distribution patterns
- Nationality and demographic breakdowns
- Loyalty tier analysis

### Financial Analysis
- Correlation analysis between financial variables
- Income vs. wealth accumulation patterns
- Credit utilization analysis
- Investment and savings behavior

### Visualizations
- Distribution plots for key metrics
- Correlation heatmaps
- Scatter plots for relationship analysis
- Categorical data visualizations

## 📊 Dashboard Features

The Power BI dashboard (`Banking Dashboard (2025).pbix`) provides:
- Interactive customer segmentation views
- Financial performance metrics
- Geographic distribution analysis
- Loyalty program effectiveness
- Risk assessment visualizations

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required Python packages:
  ```
  pandas
  numpy
  matplotlib
  seaborn
  ```
- Microsoft Power BI Desktop (for dashboard viewing)

### Installation
1. Clone or download the project
2. Install required Python packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open the Jupyter notebook:
   ```bash
   jupyter notebook BankEDA.ipynb
   ```

### Usage
1. **Data Analysis**: Open `BankEDA.ipynb` to explore the complete analysis
2. **Dashboard**: Open `Banking Dashboard (2025).pbix` in Power BI Desktop
3. **Data Access**: All datasets are available in the `Data/` folder

## 📋 Key Insights

Based on the analysis, key findings include:
- Customer segmentation by income bands and loyalty tiers
- Correlation patterns between age, income, and wealth accumulation
- Geographic and demographic distribution of banking customers
- Risk assessment patterns across different customer segments

## 🔧 Technical Details

- **Data Size**: 3,000+ customer records
- **Analysis Tool**: Python (Pandas, NumPy, Matplotlib, Seaborn)
- **Visualization**: Power BI Dashboard
- **Data Format**: CSV files with relational structure

## 📝 Author

YASH NAYAN



---
