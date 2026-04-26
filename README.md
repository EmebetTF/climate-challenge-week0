# African Climate Trend Analysis for COP32 Preparation

Exploratory climate data analysis project developed for the 10 Academy Artificial Intelligence Mastery Week 0 Challenge.

This project analyzes historical climate and weather patterns across:

- Ethiopia  
- Kenya  
- Sudan  
- Tanzania  
- Nigeria  

using NASA POWER climate data (2015–2026) to surface evidence-backed insights relevant to climate vulnerability and policy framing ahead of COP32.

---

## Project Objectives

This project aims to:

- Profile and clean historical climate data
- Explore temperature, precipitation, humidity and wind trends
- Compare climate variability across five African countries
- Develop data-driven climate vulnerability insights
- (Optional) Deliver an interactive Streamlit dashboard

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── notebooks/
│   ├── ethiopia_eda.ipynb
│   └── compare_countries.ipynb
├── src/
│   ├── data_cleaning.py
│   └── eda_utils.py
├── scripts/
├── tests/
├── app/                  # Optional Streamlit dashboard
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Environment Setup

### Clone Repository

```bash
git clone https://github.com/<your-username>/climate-challenge-week0.git
cd climate-challenge-week0
```

---

## Create Virtual Environment

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Core Dependencies

Main libraries used:

- pandas  
- numpy  
- matplotlib  
- seaborn  
- scipy  
- jupyter  
- pytest

---

## Running the Analysis

Launch Jupyter:

```bash
jupyter notebook
```

Open and run:

```text
notebooks/ethiopia_eda.ipynb
```

For cross-country comparison:

```text
notebooks/compare_countries.ipynb
```

---

## Data Handling

Raw datasets are intentionally excluded from version control.

Ignored via `.gitignore`:

```gitignore
data/
*.csv
.ipynb_checkpoints/
.venv/
```

Cleaned outputs are generated locally and not committed.

---

## Git Workflow

This repository uses:

- Feature branches  
- Pull-request merges  
- Conventional Commits  

Examples:

```bash
init: add repository scaffolding
ci: add github actions workflow
feat: add Ethiopia EDA notebook
```

---

## Continuous Integration

GitHub Actions validates:

- Python environment setup
- Dependency installation
- Basic CI checks on push and pull request

Workflow:

```text
.github/workflows/ci.yml
```

---

## Climate Analysis Scope

Analysis includes:

### Single-Country EDA
- Data quality profiling
- Missing value handling
- Outlier analysis
- Temperature trend analysis
- Seasonal precipitation analysis
- Correlation and distribution exploration

### Cross-Country Comparison
- Temperature variability comparison
- Precipitation instability comparison
- Extreme heat and drought indicators
- Climate vulnerability ranking

---

## Optional Streamlit Dashboard

If enabled:

Run locally:

```bash
streamlit run app/main.py
```

Features:

- Country selector
- Year range filter
- Variable selection
- Interactive climate trend visualizations

---

## References

Data Sources:

- NASA POWER Data Access Viewer  
- World Bank Climate Knowledge Portal  
- WMO State of Climate in Africa 2024  
- IPCC Sixth Assessment Report (Africa)

Documentation:

- Streamlit Docs  
- Conventional Commits  
- GitHub Actions Documentation

---

## Reproducibility Notes

To reproduce results:

1. Clone repository  
2. Create virtual environment  
3. Install requirements  
4. Add raw climate CSVs under local `data/` directory  
5. Run notebooks in sequence

---

## Author

Developed as part of the 10 Academy Artificial Intelligence Mastery Challenge.
