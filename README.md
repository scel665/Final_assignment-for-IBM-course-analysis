# Final_assignment-for-IBM-course-analysis
Data analysis assignment on Tesla and GameStop (GME). Web scraping stock and revenue data using BeautifulSoup and requests, data cleaning with Pandas, and visualization with Matplotlib.

# Tesla and GameStop Data Analysis

This project demonstrates how to collect, clean, and visualize financial data for **Tesla (TSLA)** and **GameStop (GME)**.

## 📌 Overview
- **Web Scraping**: Used `requests` and `BeautifulSoup` to scrape historical revenue and stock data from online sources.
- **Data Cleaning**: Processed the scraped data into structured tables using `pandas`. Performed cleaning steps such as removing missing values, formatting dates, and converting revenue to numeric format.
- **Data Visualization**: Applied `matplotlib` to create line plots and bar charts for historical stock prices and quarterly revenues.

## 🛠️ Tools & Libraries
- Python 3.x
- [requests](https://docs.python-requests.org/)
- [BeautifulSoup (bs4)](https://www.crummy.com/software/BeautifulSoup/)
- [pandas](https://pandas.pydata.org/)
- [matplotlib](https://matplotlib.org/)

## 📊 Key Features
- Extract Tesla and GameStop quarterly revenue data from the web.
- Clean raw HTML data into a structured pandas DataFrame.
- Visualize:
  - Historical **stock closing prices** (line chart).
  - Historical **quarterly revenues** (bar chart).
- Combine both visualizations for comparison.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/final-assignment.git
   cd final-assignment
