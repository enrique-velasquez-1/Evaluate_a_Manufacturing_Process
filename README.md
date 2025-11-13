# Evaluate a Manufacturing Process

## Project Description
Manufacturing processes vary, and ensuring consistent quality requires careful monitoring and adjustment. Sometimes, the adjustments can be too extreme and may have the opposite effect, reducing quality. Apply SQL window functions, partitioning and summary statistics to manufacturing data to identify if any adjustments were wrong for the company.

## INSTRUCTIONS
1. Analyze the manufacturing_parts table and determine whether the manufacturing process is performing within acceptable control limits:
Create an alert that flags whether the height of a product is within the control limits for each operator using the formulas provided in the workbook.
The final query should return the following fields: operator, row_number, height, avg_height, stddev_height, ucl, lcl, alert, and be ordered by the item_no.
The alert column will be your boolean flag.
Use a window function of length 5 to calculate the control limits, considering rows up to and including the current row; incomplete windows should be excluded from the final query output. Save this DataFrame as alerts.

## Key Features
- SQL data analysis
- WINDOW Class
- Summary functions
- SQL Arithmetic
- SUBQUERIES
- Data Manipulation
- Reporting in SQL


## Files
- 'Evaluate_a_Manufacturing_Process.ipynb' → main Jupyter notebook with the code and analysis
- manufacturing_parts and parts CSV file
- README.md file

## Author
Argenis Enrique Velasquez Duarte

