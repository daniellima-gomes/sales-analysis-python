# Sales Analysis with Python (`sales-analysis-python`)

Consolidation and analysis of branch sales data using Python and Pandas to identify best-selling products, highest-revenue items, and top-performing brands.

## 🎯 Project Overview
In retail operations with multiple branches, sales and returns data are often exported into separate CSV files per location. Manually merging and analyzing these spreadsheets is time-consuming and prone to errors. This project automates the file consolidation process and generates key commercial rankings.

## 🛠️ Technologies Used
* **Python 3**
* **Pandas** (data manipulation, concatenation, grouping, and sorting)
* **OS module** (automated directory listing and file filtering)
* **Google Colab** (development and interactive execution)

## ⚙️ How It Works
1. **Directory Scanning:** Lists all CSV files inside the data folder using `os.listdir()`.
2. **File Filtering:** Filters relevant sales files dynamically based on filename patterns.
3. **Data Consolidation:** Reads each branch CSV file with `pd.read_csv()` and compiles all records into a unified DataFrame using `pd.concat()`.
4. **Business Analysis & Ranking:** Groups consolidated data by product/brand and sorts metrics to highlight:
   * Best-selling products (by quantity sold)
   * Highest-revenue products
   * Top-performing brands/stores

## 📂 Repository Structure
* `Consolidar_vendas_filiais.ipynb` — Main Jupyter Notebook containing the step-by-step data consolidation and analysis logic.
* `LICENSE` — MIT License.
