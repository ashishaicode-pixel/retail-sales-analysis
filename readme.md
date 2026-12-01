# Retail Sales Analysis (Sample Superstore)

## Project Description
This project performs Exploratory Data Analysis (EDA) on the Sample Superstore dataset using Python, Pandas, and NumPy.  
The goal is to analyze sales, profit, discounts, and regional performance to uncover business insights.

## Dataset
- **Source**: Sample Superstore Dataset (Kaggle)
- **File**: `SampleSuperstore.csv`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn (for visualizations)
- Jupyter Notebook

## Project Structure
retail-sales-analysis/
├── data/
│   └── SampleSuperstore.csv
├── notebooks/
│   └── sales_analysis.ipynb
├── README.md
└── requirements.txt


## Key Insights
- Technology is the most profitable category.
- Tables and Bookcases generate high sales but negative profit.
- High discounts are strongly linked to losses.
- Consumer segment contributes the highest revenue and profit.
- California and New York are the top performing states.
- Several states are operating at a loss.

## How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/ashishaicode-pixel/retail-sales-analysis.git
cd retail-sales-analysis
pip install -r requirements.txt
jupyter notebook notebooks/sales_analysis.ipynb