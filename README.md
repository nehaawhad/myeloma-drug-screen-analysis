# Multiple Myeloma Drug Screen Analysis

## Business Problem
A biotech R&D team completed a high-throughput compound screen of 1,912 small 
molecules across 43 myeloma cell lines. The goal was to identify the most potent 
compounds, characterize which cell line genetic profiles drive drug sensitivity or 
resistance, and surface actionable insights to prioritize candidates for Phase II trials.

## Dataset
- **Source:** Hughitt et al., Nature Scientific Data 2025
- **DOI:** https://doi.org/10.5281/zenodo.14902712
- **Size:** 1,912 compounds × 43 human myeloma cell lines (HMCL)
- **Assay:** CellTiter-Glo viability at 11 doses (48hr exposure)

## Tools Used
| Tool | Purpose |
|---|---|
| Python (pandas, scipy, scikit-learn) | Data ingestion, cleaning, EDA, clustering |
| SQLite | Data storage and business queries |
| Jupyter Notebook | Analysis notebooks |
| Power BI | Interactive dashboard |
| Git + GitHub | Version control |

## Project Structure
```
myeloma-drug-screen-analysis/
├── notebooks/
│   ├── 01_data_ingestion_cleaning.ipynb
│   ├── 02_sql_analysis.ipynb
│   ├── 03_eda.ipynb
│   └── 04_analysis_segmentation.ipynb
├── sql/
│   └── queries.sql
├── dashboard/
│   ├── page1_executive_summary.png
│   ├── page2_cell_line_analysis.png
│   └── page3_drug_class_analysis.png
├── data/
│   └── processed/    ← cleaned outputs
└── README.md
```

## Key Findings

### 1. Drug Potency
- **Cephalomannine** ranked as most potent compound 
  (median AC50 = 0.0011 µM across 41 cell lines)
- **Carfilzomib** (FDA-approved myeloma drug) independently 
  rediscovered as top performer — validating the pipeline
- **Cell cycle drugs** most potent class — 61.7% of combinations 
  below 1µM threshold

### 2. Cell Line Clustering
- K-Means clustering identified **2 distinct cell line profiles**
- **Highly sensitive cluster** (8 cell lines) — predominantly 
  t(11;14) and t(8;14) translocations
- **Resistant cluster** (35 cell lines) — concentrated t(4;14) 
  and t(14;16) translocations — consistent with known high-risk 
  myeloma genetics

### 3. FDA Approval Status
- **144 highly potent drugs** (AC50 < 0.1µM) identified
- **57 (39.58%)** already FDA Approved
- **16 (11.11%)** in active clinical trials (Phase I-III)

## Dashboard Preview

### Executive Summary
![Executive Summary](dashboard/page1_executive_summary.png)

### Cell Line Analysis
![Cell Line Analysis](dashboard/page2_cell_line_analysis.png)

### Drug Class Analysis
![Drug Class Analysis](dashboard/page3_drug_class_analysis.png)

## Data Citation
Hughitt, V.K., Simmons, J., & Mock, B. (2025). Human Myeloma Cell 
Line (HMCL) NCATS MIPE 4.0 Drug Screen Dataset. Zenodo. 
https://doi.org/10.5281/zenodo.14902712
```

4. Press **Ctrl + S**

---

### Then push the README to GitHub

In Git Bash:
```
git add README.md
```
```
git commit -m "Add project README with findings and dashboard screenshots"
```
```
git push