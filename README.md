<div align="center">

# 📚 Books Data Pipeline

### Scrape → Clean → Visualize → Publish

An end-to-end data project that collects 1,000 books from the web, cleans the data with pandas, and presents the insights in a live interactive dashboard.

[![Live Demo](https://img.shields.io/badge/🔗_Live_Demo-Open_Dashboard-2f6f5e?style=for-the-badge)](https://jesciarul.github.io/Mid_assesment/)

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-Web_Scraping-green)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Chart.js](https://img.shields.io/badge/Chart.js-Dashboard-ff6384?logo=chartdotjs&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?logo=github)

</div>

---

## 🌐 Live Dashboard

👉 **[https://jesciarul.github.io/Mid_assesment/](https://jesciarul.github.io/Mid_assesment/)**

Explore the data interactively, with no installation needed:

- 📊 Summary cards: total books, categories, average price and average rating
- 💷 Price distribution histogram
- ⭐ Rating distribution chart
- 🏷️ Top 15 categories by number of books and by average price
- 🔎 Category dropdown to filter the stats and charts

---

## 📖 About the Project

This project demonstrates a complete data workflow using real web data from [Books to Scrape](https://books.toscrape.com/):

| Step | What happens | Tools |
|------|--------------|-------|
| 1️⃣ **Collect** | Scrapes every book across all 50 categories, following pagination | `requests`, `BeautifulSoup` |
| 2️⃣ **Clean** | Fixes encoding issues, strips whitespace, converts prices to numbers | `pandas` |
| 3️⃣ **Explore** | Creates charts for categories, prices and ratings | `seaborn`, `matplotlib` |
| 4️⃣ **Publish** | Presents the results as a live web dashboard | `Chart.js`, GitHub Pages |

---

## 🗂️ Dataset

**1,000 books · 50 categories · 4 fields**

| Column | Description | Example |
|--------|-------------|---------|
| `Category` | Book genre | `Travel` |
| `Book Name` | Full title | `It's Only the Himalayas` |
| `Rating` | Star rating (One to Five) | `Two` |
| `Price` | Price in GBP (£) | `45.17` |

---

## 📁 Project Structure

```
Mid_assesment/
├── index.html               # Live dashboard (GitHub Pages)
├── web_scrapping.py         # Scrapes the website → books_data.csv
├── data_cleaning.py         # Cleans raw data → cleaned_books_data.csv
├── data_visualization.py    # Generates Seaborn/Matplotlib charts
├── books_data.csv           # Raw scraped data
├── cleaned_books_data.csv   # Cleaned dataset
└── README.md
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/JesciArul/Mid_assesment.git
cd Mid_assesment
```

**2. Install dependencies**

```bash
pip install requests beautifulsoup4 pandas seaborn matplotlib
```

**3. Run the pipeline**

```bash
python web_scrapping.py        # Scrape the data (takes a few minutes)
python data_cleaning.py        # Clean the data
python data_visualization.py   # Generate the charts
```

> 💡 The CSV files are already included, so you can run the visualization script straight away.

---

## ⚙️ How It Works

<details>
<summary><b>🕸️ Web Scraping</b> (<code>web_scrapping.py</code>)</summary>

- Fetches the catalogue page and collects all category links from the sidebar
- Loops through each category and follows the **Next** button until every page is scraped
- Extracts the title, star rating (from the CSS class) and price of each book
- Saves everything to `books_data.csv`
</details>

<details>
<summary><b>🧹 Data Cleaning</b> (<code>data_cleaning.py</code>)</summary>

- Splits columns if the file was read as a single column
- Strips whitespace from all fields
- Removes the currency symbol (including the garbled `Â£` artifact) and converts `Price` to `float`
- Drops rows with missing values
- Saves the result to `cleaned_books_data.csv`
</details>

<details>
<summary><b>📊 Visualization</b> (<code>data_visualization.py</code>)</summary>

| Plot | Type | Insight |
|------|------|---------|
| Books per category | Count plot | Which categories dominate |
| Price distribution | Histogram + KDE | How prices are spread |
| Rating distribution | Count plot | How ratings are distributed |
| Price vs. rating | Scatter plot | Do pricier books rate higher? |
| Price by category | Box plot | Price ranges and outliers |
</details>

---

## 🔧 Possible Improvements

- Fix the encoding at the source with `response.encoding = 'utf-8'` in the scraper
- Convert rating words (`One`–`Five`) to numbers before using `.astype(int)`
- Let the visualization script read `cleaned_books_data.csv` instead of repeating the cleaning code
- Add a `requirements.txt` and a short delay between requests
- Extend the dataset with availability and product descriptions

---

## ⚠️ Disclaimer

Data is scraped from [Books to Scrape](https://books.toscrape.com/), a sandbox site built for practicing web scraping. This project is for educational purposes only.

---

<div align="center">

### 👩‍💻 Author

**Jesci Arul**

[![GitHub](https://img.shields.io/badge/GitHub-JesciArul-181717?logo=github)](https://github.com/JesciArul)

⭐ If you found this project useful, consider giving it a star!

</div>
