# 📚 Books Data Pipeline: Scrape, Clean & Visualize

A small end-to-end data project that scrapes book data from [Books to Scrape](https://books.toscrape.com/), cleans it with pandas, and explores it through visualizations built with Seaborn and Matplotlib.

## Overview

The project walks through the three core steps of a basic data workflow:

1. **Collect**: scrape every book across all categories (with pagination support).
2. **Clean**: fix formatting and encoding problems and convert columns to proper data types.
3. **Explore**: visualize category sizes, price distribution, ratings and the relationships between them.

The scraped dataset contains **1,000 books** with four fields:

| Column      | Description                              | Example                  |
|-------------|------------------------------------------|--------------------------|
| `Category`  | Book genre/category                      | `Travel`                 |
| `Book Name` | Full title of the book                   | `It's Only the Himalayas`|
| `Rating`    | Star rating (One to Five)                | `Two`                    |
| `Price`     | Price in GBP (£)                         | `45.17`                  |

## Project Structure

```
Mid_assesment/
├── web_scrapping.py          # Scrapes the website and writes books_data.csv
├── data_cleaning.py          # Cleans the raw CSV and writes cleaned_books_data.csv
├── data_visualization.py     # Cleans the data and generates the charts
├── books_data.csv            # Raw scraped data
├── cleaned_books_data.csv    # Cleaned dataset
└── README.md
```

## Tech Stack

- **Python 3.8+**
- [`requests`](https://pypi.org/project/requests/) for HTTP requests
- [`BeautifulSoup4`](https://pypi.org/project/beautifulsoup4/) for HTML parsing
- [`pandas`](https://pandas.pydata.org/) for data cleaning and manipulation
- [`seaborn`](https://seaborn.pydata.org/) and [`matplotlib`](https://matplotlib.org/) for visualization

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/JesciArul/Mid_assesment.git
cd Mid_assesment
```

### 2. Install dependencies

```bash
pip install requests beautifulsoup4 pandas seaborn matplotlib
```

### 3. Run the pipeline

```bash
# Step 1: Scrape the data (takes a few minutes; it visits every category page)
python web_scrapping.py

# Step 2: Clean the data
python data_cleaning.py

# Step 3: Generate the visualizations
python data_visualization.py
```

> The repo already includes the generated CSV files, so you can jump straight to step 3 if you just want to see the charts.

## How It Works

### 🕸️ Web Scraping (`web_scrapping.py`)
- Fetches the site's main catalogue page and extracts all category links from the sidebar.
- Loops through each category and follows the **"next"** button until every page is scraped.
- Extracts the title, star rating (from the CSS class) and price for each book.
- Saves everything to `books_data.csv`.

### 🧹 Data Cleaning (`data_cleaning.py`)
- Detects and splits columns if the CSV was read as a single tab-separated column.
- Strips whitespace from all fields.
- Removes the currency symbol (including the garbled `Â£` encoding artifact) and converts `Price` to `float`.
- Drops rows with missing values.
- Saves the result to `cleaned_books_data.csv`.

### 📊 Visualization (`data_visualization.py`)
Generates five plots:

| Plot                           | Type            | Insight                                   |
|--------------------------------|-----------------|-------------------------------------------|
| Books per category             | Count plot      | Which categories dominate the catalogue   |
| Price distribution             | Histogram + KDE | How book prices are spread                |
| Rating distribution            | Count plot      | How ratings are distributed               |
| Price vs. rating               | Scatter plot    | Whether higher prices mean better ratings |
| Price distribution by category | Box plot        | Price ranges and outliers per category    |

## Known Issues & Possible Improvements

- **Encoding:** the `Â£` characters in `books_data.csv` come from the response being decoded with the wrong encoding. Adding `response.encoding = 'utf-8'` after each `requests.get()` call in `web_scrapping.py` fixes this at the source.
- **Rating conversion:** ratings are scraped as words (`One`–`Five`), but `data_cleaning.py` calls `.astype(int)` on them. Mapping the words to numbers first (`{"One": 1, "Two": 2, ...}`) will make that step work and enable numeric analysis.
- **Duplicated logic:** cleaning code exists in both `data_cleaning.py` and `data_visualization.py`. The visualization script could simply read `cleaned_books_data.csv`.
- **Politeness:** adding a short `time.sleep()` between requests and a `requirements.txt` would make the project more robust and easier to reproduce.
- **Ideas for extension:** save charts as PNGs, add more fields (availability, product description), or build a simple dashboard.

## Disclaimer

The data is scraped from [Books to Scrape](https://books.toscrape.com/), a sandbox website built specifically for practicing web scraping. This project is for educational purposes only.

## Author

**Jesci Arul**
GitHub: [@JesciArul](https://github.com/JesciArul)
