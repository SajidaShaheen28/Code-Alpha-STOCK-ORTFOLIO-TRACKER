# Stock Portfolio Tracker

**Python Programming Internship - Project 01**
**(CODE ALPHA)**

Prepared by: **Sajida Shaheen**
Batch: 1st August - 30th August

## Project Description

Stock Portfolio Tracker is a simple Python project that calculates the total value of stocks purchased by a user. The program provides a list of available stocks with their prices and allows the user to select stocks and enter their quantities.

It calculates the investment value for each stock and displays the **total investment value**. The program also saves the final result in a text file named **portfolio.txt**.

This project uses Python concepts such as **dictionaries, loops, conditional statements, user input, calculations, and file handling**.

## Objective

To develop a simple Python program that calculates and tracks the **total investment value of purchased stocks**.

## Features

- Displays a list of available stocks with their current prices
- Takes user input for the number of stocks to purchase
- Accepts stock name and quantity from the user
- Validates whether the entered stock exists in the list
- Calculates investment value for each stock
- Calculates and displays the total investment value
- Saves the final result to `portfolio.txt`

## Available Stocks

| Stock  | Price ($) |
|--------|-----------|
| AAPL   | 180       |
| TSLA   | 250       |
| GOOGL  | 140       |
| MSFT   | 320       |
| AMZN   | 150       |

## How to Run

1. Open the notebook file (`.ipynb`) in Jupyter Notebook, Google Colab, or any compatible environment.
2. Run the code cell containing the program.
3. When prompted, enter the number of stocks you want to buy.
4. For each stock, enter the stock name (from the available list) and the quantity.
5. The program will display the investment value for each stock and the total investment value.
6. The result will also be saved automatically in a file named `portfolio.txt` in the same directory.

## Sample Output

```
Available Stocks:
AAPL = $180
TSLA = $250
GOOGL = $140
MSFT = $320
AMZN = $150

Enter the number of stocks you want to buy: 2

Enter stock name: AAPL
Enter quantity: 3
Investment in AAPL = $540

Enter stock name: TSLA
Enter quantity: 2
Investment in TSLA = $500

Total Investment Value = $1040
Result saved in portfolio.txt
```

## Technologies Used

- Python 3

## Concepts Covered

- Dictionaries
- Loops (`for`, `range`)
- Conditional statements (`if`/`else`)
- User input handling
- Basic arithmetic calculations
- File handling (writing to a `.txt` file)

## Output File

After running the program, a file named `portfolio.txt` will be created/updated in the working directory, containing the total investment value.
