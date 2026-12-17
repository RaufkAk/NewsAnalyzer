# NewsAnalyzer

NewsAnalyzer is a Turkish-language Streamlit dashboard for collecting news and exploring trends, keywords and individual articles. It stores articles in a local SQLite database.

## Run locally

Use Python 3.11 in a virtual environment. Start in the repository root so the app can find `news.db`.

```sh
git clone https://github.com/RaufkAk/NewsAnalyzer.git
cd NewsAnalyzer
python -m venv .venv
```

Activate the environment in PowerShell with `.\.venv\Scripts\Activate.ps1` or in Bash with `source .venv/bin/activate`. Then run

```sh
python -m pip install -r requirements.txt
python -m streamlit run MainPage.py
```

## Explore the dashboard

1. Open the local URL printed by Streamlit. Select **Genel Bakış** for an overview of stored articles.
2. Use **Trend Analizi** and **Anahtar Kelimeler** to explore patterns, then **Haberler** to inspect individual articles.
3. To collect fresh articles, choose **YENİ HABERLER ÇEK** on the main page. This requires network access and writes to `news.db`. Back up the database first if you want to preserve the original dataset.

## Project structure

| Path | Purpose |
| --- | --- |
| `MainPage.py` | Starts Streamlit and initializes shared components |
| `scraper/` | Collects articles from external sources |
| `database/` | Handles SQLite storage |
| `analyzer/` | Contains sentiment analysis logic |
| `dashboard/` and `pages/` | Provide shared UI components and dashboard views |

## Known limitations

- Collection depends on the availability and page structure of external news sites.
- The **Test Verisi Ekle** button currently builds sample records in memory without saving them. Use the existing database or the live collection flow to populate the dashboard.
