Welcome to the tar wiki!
Function: q01()
This function loads transaction data from a CSV file, filters for transactions in the United States, and visualizes the number of transactions per US state using a bar chart. The chart is saved as a PNG file.

Steps:
Load and clean the data:
Load a CSV file and remove any extra spaces from column names.
Filter for US transactions:
The data is filtered to include only transactions where the shipping country is "US".
Count transactions by state:
The function counts how many transactions occurred for each shipping state.
Create a bar chart:
A bar chart is generated, showing the number of transactions per state.
Save and display the chart:
The chart is saved as a PNG file (mychart01.png) and displayed.
Requirements:
Libraries: pandas, matplotlib
Data: A CSV file containing transaction data with at least the following columns:
shippingCountry: The country where the product was shipped.
shippingState: The state where the product was shipped (for US transactions).
transactionAmountUSD: The transaction amount.