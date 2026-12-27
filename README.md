# Electrification in the news: a scraper for the Brazilian auto industry

Searches Brazilian news sites for keywords about vehicle electrification and saves the articles to a CSV file for text analysis.

🇧🇷 *Raspador de notícias sobre eletrificação na indústria automotiva brasileira.*

**Status:** research prototype, last updated in February 2025. Sites change, so some selectors may need updating.

## Sources

| Site | Scraper |
|---|---|
| Diário do Vale | `Website_Scrapper` (base class) |
| AutoData | `AutoDataScrapper` |
| Diário do Grande ABC | `DiarioABCScrapper` |
| SIMEC, the metalworkers' union of Curitiba | `SindicatoCuritibaScrapper` |

## How it works

Each site has two classes: a **scraper**, which searches and collects links with Selenium, and a **cleaner**, which extracts the title, text, author and date with BeautifulSoup. To add a site, inherit from `Website_Scrapper` and `Content_Cleaner`, and override what differs.

| File | Role |
|---|---|
| `interface.py` | Sites and keywords to search |
| `controller.py` | Runs the search for each site and keyword |
| `scrapper.py` | Scraper and cleaner classes |
| `clean_csv.py` | Removes duplicate articles by URL |

## Run it

You need Firefox installed.

```bash
pip install -r requirements.txt
python controller.py
```

Choose the sites and keywords in `interface.py` first. The program asks for a name for the output file.
