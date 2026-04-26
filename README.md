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
---

## Repository Structure

```text
├── .vscode/
│   └── settings.json
├── .github/
│   └── workflows/
│       └── unittests.yml
├── .gitignore
├── requirements.txt
├── README.md
├── src/
├── notebooks/
│   ├── __init__.py
│   └── README.md
├── tests/
│   └── __init__.py
└── scripts/
    ├── __init__.py
    └── README.md
```

---

## Environment Setup

### Clone Repository

```bash
git clone https://github.com/EmebetTF/climate-challenge-week0.git
cd climate-challenge-week0
```

---

## Create Virtual Environment

### macOS

```bash
conda create --name 10academy
conda activate 10academy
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

## Reproducibility Notes

To reproduce results:

1. Clone repository  
2. Create virtual environment  
3. Install requirements  
4. Add raw climate CSVs under local `data/` directory  
5. Run notebooks in sequence

---

## Author

Developed by Emebet Tadesse Fentie as part of the 10 Academy Artificial Intelligence Mastery Challenge.
