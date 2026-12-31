# SmartLead Extractor

A small Streamlit demonstration of a B2B lead-scoring workflow. It uses a local sample dataset, applies transparent title-based rules, displays the scored leads, and lets the user download the result as CSV.

## What it does

1. Loads a small, hard-coded sample lead list.
2. Assigns a qualitative score using the contact's job title:
   - **High** for CEO or founder titles.
   - **Medium** for marketing or sales titles.
   - **Low** for other titles.
3. Displays the scored records in Streamlit.
4. Exports the result as a downloadable CSV file.

> **Scope:** The current scraper is a mock-data provider. It does not crawl LinkedIn, Crunchbase, or live company websites, and the scoring is rule-based rather than an AI model. Use synthetic or properly authorized data when extending it.

## Tech stack

- Python
- Streamlit
- pandas

## Run locally

```bash
git clone https://github.com/pratyush-1235/SMARTLEAD-EXTRACTOR.git
cd SMARTLEAD-EXTRACTOR
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start the app:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

## Project structure

- `app.py` — Streamlit interface and workflow orchestration.
- `scraper.py` — returns sample lead records.
- `lead_scorer.py` — title-based scoring rules.
- `utils.py` — CSV export helper.
- `leads.csv` — sample output data.

## Extending the project

A production implementation would need an authorized data source, source-specific rate limits and terms-of-service checks, data validation, deduplication, and a documented scoring model. Do not collect or store personal contact information without an appropriate lawful basis.

## License

No explicit license file is currently included. All rights remain with the repository owner unless a license is added.
