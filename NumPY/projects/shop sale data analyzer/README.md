# Shop Sales Data Analyzer

A beginner-to-intermediate Python project that reads shop sales records from a CSV file, validates the data, calculates revenue, and summarizes sales to produce useful business insights.

## Project Goals

- Practice Python fundamentals through a practical project.
- Read and process CSV data.
- Identify missing or invalid sales records.
- Use NumPy for numerical calculations.
- Summarize sales by product.
- Save the analysis in a report file.

## Features

- Reads sales data from `sales.csv`.
- Removes surrounding whitespace from fields.
- Validates product names, quantities, and prices.
- Separates valid records from rejected records.
- Calculates revenue for each record using `quantity × price`.
- Calculates total quantity sold and total revenue.
- Computes basic statistics such as mean, minimum, and maximum.
- Summarizes total quantity and revenue for each product.
- Identifies products with the highest and lowest revenue.
- Saves the results to `report.txt`.

> Only keep features in this list that are implemented in your current code.

## Technologies

- Python 3
- NumPy
- CSV file handling

## Project Structure

```text
Shop_Sales_Analyzer/
├── main.py       # Main analysis program
├── sales.csv     # Input sales data
├── report.txt    # Generated analysis report
└── README.md     # Project documentation
```

## Input Data Format

The input CSV should contain these columns:

```csv
Product,Quantity,Price
Notebook,20,50
Pen,50,10
Bag,5,800
Pencil,30,5
Notebook,15,50
Eraser,25,5
Bottle,10,120
Pen,40,10
Bag,2,800
Pencil,50,5
```

- `Product`: Product name.
- `Quantity`: Number of units sold.
- `Price`: Price per unit, in rupees.

## How to Run

1. Install Python 3.
2. Open a terminal in the project directory.
3. Install NumPy if it is not already installed:

   ```bash
   python -m pip install numpy
   ```

4. Make sure `sales.csv` is in the same directory as `main.py`.
5. Run the program:

   ```bash
   python main.py
   ```

6. Review the output in the terminal and, if implemented, the generated `report.txt`.

## Calculations

For each record:

```text
Revenue = Quantity × Price
```

The program can then aggregate quantities and revenue across all valid records and group records by product.

## Data Validation

The project checks for issues such as:

- Empty product names.
- Quantities or prices that cannot be converted to numbers.
- Negative quantities or prices.

Invalid records should be placed in a rejected-record collection rather than included in the sales calculations. Whether zero quantities or prices are allowed depends on the project's chosen validation rules.

## Example Insights

After running the program, the report can show:

- Total valid records processed.
- Total items sold.
- Total revenue.
- Average, minimum, and maximum prices or sales values.
- Quantity and revenue for each product.
- Products with the highest and lowest revenue.
- Rejected records, where applicable.

The exact output depends on the input data and the features implemented in `main.py`.

## Learning Outcomes

- Python lists, loops, conditions, and functions.
- Nested indexing and data extraction.
- Exception handling with `try` and `except`.
- Reading and writing files.
- CSV data processing and validation.
- NumPy arrays, data types, aggregation, and Boolean masking.
- Debugging, testing, and documenting a project.

## Future Improvements

- Add Pandas for more advanced data analysis.
- Create charts with Matplotlib.
- Support larger datasets and more detailed validation.
- Add automated tests.

## Author

Created as a Python and NumPy learning project.
