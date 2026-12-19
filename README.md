# Launatrausti

Salary transparency for Iceland, in the spirit of levels.fyi but built only from public data. Icelandic companies file annual reports that state total wage costs and average headcount, so dividing one by the other gives an average salary per company. Launatrausti collects those reports and adds national occupation statistics, union wage tables and salary surveys. It ranks employers, estimates salaries for job listings and shows what a target salary means after tax.

**Status:** prototype built March–April 2026 and no longer developed; the UI is in Icelandic. Figures are directional. See [Limitations](#limitations).

![Company page: average monthly salary from the 2023 annual report, compared with the industry and the national average](docs/screenshots/company.png)

## What's in it

| Page | What it does |
|---|---|
| `/` | Companies ranked by average monthly salary from their annual reports |
| `/company/{id}` | One company over the years, compared with its industry and the national average (Statistics Iceland) |
| `/samanburdur` | Salaries by occupation, from Statistics Iceland and union salary surveys (VR, VFÍ, SSF) |
| `/jobs` | Job listings with an estimated salary when the ad doesn't state one |
| `/stettarfelog` | Unions compared: fees, pension contributions, sick pay and other benefits |
| `/reiknivel` | Take-home pay calculator using Icelandic tax brackets, pension and union fees |

There is also a JSON API: `/api/companies`, `/api/company/{id}`, `/api/benchmarks`, `/api/salaries`, `/api/occupations`, `/api/jobs`, `/api/unions` and `/health`.

The bundled `launatrausti.db` contains:
- 466 companies and 226 annual-report extractions
- 5,408 occupation rows from Statistics Iceland
- 421 union salary-survey rows (VR and VFÍ)
- 105 union wage-table rows
- 1,432 job listings

## Run it

Requires Python 3.12.

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt pytest pdfplumber anthropic
.venv/bin/uvicorn src.main:app --reload      # http://localhost:8000
.venv/bin/pytest -q                          # 119 tests
```

## How it works

**Data pipeline** (`scripts/run_pipeline.py` runs the stages)
1. **Annual reports:** `scrape_arsreikningar.py` downloads filings from the Skatturinn register. `src/extractor.py` pulls the text with pdfplumber, and Claude (Haiku) extracts wage costs, headcount, revenue and profit into a typed result with a confidence value. A regex-only extractor handles simple layouts without a model. Each attempt is recorded in `scrape_log`, so batches resume and skip work already done.
2. **Occupations:** `src/hagstofa.py` fetches mean, median and percentile salaries by ISCO occupation from the Statistics Iceland API.
3. **Union data:** parsers turn the VR, VFÍ and SSF salary-survey PDFs and the union wage tables into rows. The source PDFs aren't redistributed here.
4. **Jobs:** `scrape_jobs.py` collects listings. Claude extracts structured fields from each free-text ad, with a regex fallback for stated salaries. `src/company_matcher.py` links the employer to a company using Icelandic-aware name normalisation (accents, definite articles, legal suffixes).

**Salary estimates for jobs** (`src/salary_engine.py`) use the strongest signal available:
1. A salary stated in the ad (confidence 0.9).
2. An occupation salary × company factor, where the factor is the company's average pay relative to the national average, clamped to 0.5–2×.
3. The company average alone.
4. The occupation salary alone.
5. The union wage floor.
6. The industry average.

Every estimate records its source and confidence, so the UI can say where a number came from.

**App:** FastAPI with Jinja templates over SQLite (`src/database.py`), versioned SQL migrations in `migrations/`, and security headers middleware (`src/security.py`). It deploys to Vercel with the database bundled read-only (`vercel.json`, `api/index.py`).

Research on each data source, including access, licensing and what each one can and can't tell you, is in [`docs/data-sources/`](docs/data-sources/).

## Limitations

- **The average covers everyone.** An annual-report average includes everyone from the CEO to part-time staff. It is a company-level signal, not what a given role pays.
- **Data is behind and inconsistent.** Reports lag by 6–12 months, and companies don't book benefits and bonuses the same way.
- **Extraction can be wrong.** Required fields are checked and the model reports its own confidence, but extractions are not audited row by row. Each row keeps its confidence and source PDF.
- **Job estimates are only as good as the title match.** They depend on how well a job title matches an occupation category.
- **Known bug:** the calculator form overflows its container at some desktop widths.

## License

MIT
