# Tesla and GameStop Stock & Revenue Dashboard

## Project Overview

This project analyzes and visualizes the relationship between stock prices and company revenue for Tesla and GameStop.

The project uses Python to:

* Extract historical stock data using `yfinance`
* Scrape quarterly revenue data using `BeautifulSoup`
* Clean and prepare the datasets using `pandas`
* Create stock-price and revenue visualizations using `Matplotlib`

## Technologies Used

* Python
* Pandas
* yfinance
* Requests
* BeautifulSoup
* Matplotlib

## Companies Analyzed

1. Tesla (TSLA)
2. GameStop (GME)

## Project Workflow

1. Create ticker objects for Tesla and GameStop.
2. Extract maximum available historical stock data.
3. Reset dataframe indexes and prepare stock datasets.
4. Use web scraping to collect quarterly revenue information.
5. Clean revenue values by removing symbols and missing values.
6. Plot stock closing prices and revenue data using a dashboard-style graph.

## Key Features

* Historical stock-price extraction
* Revenue-data web scraping
* Data cleaning and preprocessing
* Tesla stock and revenue visualization
* GameStop stock and revenue visualization
* Reusable `make_graph()` function for dashboard creation

## Files

* `Revenue Data and Building a Dashboard.ipynb` — Main Jupyter Notebook containing data extraction, web scraping, cleaning, and visualization.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install yfinance pandas requests beautifulsoup4 matplotlib
```

3. Open the notebook in Jupyter Notebook or Google Colab.
4. Run all cells in sequence.

## Output

The notebook generates visual dashboards showing:

* Historical closing stock prices
* Quarterly company revenue
* Tesla stock and revenue trends up to June 2021
* GameStop stock and revenue trends up to June 2021

## Learning Outcomes

Through this project, I practiced:

* Financial data extraction
* Web scraping
* Data cleaning with Pandas
* Working with APIs and HTML tables
* Data visualization
* Building data-analysis dashboards
