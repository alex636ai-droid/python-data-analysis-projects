# Global Education Insights (1820–2020)

An exploratory data analysis project examining historical patterns in access to formal education, with a focus on global trends and country-level comparisons. The repository includes a cleaned dataset, a Python notebook, reports, a dashboard preview, and an HTML dashboard artifact.

## Project at a glance

- **Dataset:** 468 records with 6 columns in the supplied cleaned CSV.
- **Coverage:** 1820–2020 across world, regional, and country records as described in the accompanying project documentation.
- **Analysis:** data inspection, quality checks, descriptive statistics, trend analysis, and visual exploration.
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Repository structure

```text
Global-Education-Insights/
├── data/
│   └── Cleaned_Dataset.csv
├── notebooks/
│   └── Global_Education_Analysis.ipynb
├── dashboard/
│   └── Insights_Dashboard.html
├── images/
│   └── Dashboard_Preview.png
├── reports/
│   ├── Global_Education_Analysis_Report.pdf
│   ├── PowerBI_Implementation_Guide.pdf
│   ├── Project_Documentation.pdf
│   └── Summary_Report.pdf
├── requirements.txt
└── README.md
```

## Getting started

1. Clone or download this repository.
2. Install Python 3.10+ (or a compatible Python 3 environment).
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `notebooks/Global_Education_Analysis.ipynb` in Jupyter.
5. Run the notebook cells from top to bottom. The notebook reads the dataset from `data/Cleaned_Dataset.csv` using a relative path.

> Run the notebook from its own `notebooks/` folder context so the relative dataset path resolves as written.

## Dashboard

Open `dashboard/Insights_Dashboard.html` in a modern web browser to view the supplied HTML dashboard. `images/Dashboard_Preview.png` contains a static preview.

**Power BI note:** The archive contains a Power BI implementation guide, but no native `.pbix` project file was included. The HTML dashboard is not a `.pbix` file.

## Reports

The `reports/` directory contains the analysis report, summary report, project documentation, and Power BI implementation guide.

## Data notes and limitations

- The dataset is provided as part of this project archive; retain its accompanying documentation when reusing it.
- The project documentation describes different coverage patterns for country, world, and regional records. These groups should not be treated as directly interchangeable.
- Country comparisons should use comparable years and exclude aggregate rows where appropriate.
- Formal-education coverage is not a direct measure of literacy, years of schooling, or education quality.
- Historical observations are unevenly spaced; interpret year-to-year rates with care.

## Future improvements

- Add reproducible chart exports to the repository.
- Add automated data-validation tests.
- Include a native Power BI `.pbix` file if one is created and can be shared.

---

**Project:** Global Education Insights  
**Focus:** Data Analysis & Visualization  
**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter
