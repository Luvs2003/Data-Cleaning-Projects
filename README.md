# Data Cleaning Projects

Five practice projects in cleaning messy datasets with Python. Each folder has a Jupyter notebook, CSV data and its own short README.

## Projects

| # | Project | Notebook | Main cleaning steps |
|---|---------|----------|---------------------|
| 1 | [Employee](01_Employee_Data_Cleaning) | `Employee_data1.ipynb` | Replaced zero age and salary with mean and median; parsed joining dates |
| 2 | [E-commerce](02_Ecommerce_Data_Cleaning) | `ECOM_data2.ipynb` | Removed duplicates; fixed dates, prices and quantities; standardized text |
| 3 | [Banking Transactions](03_Banking_Transaction_Data_Cleaning) | `banking_transaction3.ipynb` | Cleaned amounts, dates and ages; standardized account and transaction types |
| 4 | [Healthcare Records](04_Healthcare_Data_Cleaning) | `Healthcare_data4.ipynb` | Standardized gender; validated age and phone numbers; removed duplicates |
| 5 | [Food Delivery](05_Food_Delivery_Data_Cleaning) | `food_delivery5.ipynb` | Unified dates, times and order statuses; cleaned amounts and ratings |

## Tools

- Python
- Pandas
- NumPy
- Jupyter Notebook

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Luvs2003/Data-Cleaning-Projects.git
   cd Data-Cleaning-Projects
   ```

2. Install the libraries:

   ```bash
   pip install pandas numpy notebook
   ```

3. Start Jupyter with `jupyter notebook` and open a project notebook.
4. Change the file paths in `read_csv()` and `to_csv()` to match the files in that folder. Use a different output name so the raw data isn't overwritten.

## Skills Practiced

- Handling missing and invalid values
- Removing duplicate records
- Standardizing text and categories
- Converting data types
- Parsing mixed date and time formats

## Author

[Luvs2003](https://github.com/Luvs2003)
