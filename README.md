# Student Dropout Risk Analysis — 2026

A Jupyter Notebook with answers to the nine Foundations of Computer Science questions. Code comments are short and use simple English.

## How to run

1. Download and extract the project ZIP.
2. Open a terminal inside the project directory.
3. Install packages: `python -m pip install -r requirements.txt`
4. Start JupyterLab: `jupyter lab`
5. Open `student_dropout_analysis_2026.ipynb`.
6. Choose **Kernel → Restart Kernel and Run All Cells**.

## Data

Place `student_dropout_risk_2026.csv.gz` in the `data/` directory. This compressed data file is included **only in the downloadable ZIP** so that the project can run locally, but is excluded from GitHub using `.gitignore`. Please do not publish student-level records without permission.

## Results verified on the supplied student dataset

- 100,000 students; 34 columns; no missing cells.
- Q1: 197 at-risk students.
- Q4: 0 rows with incorrect unit totals.
- Q7: risk-score dropout rates range from 0.1528 at score 0 to 0.9000 at score 8.

## Internet access for GDP

Q8 fetches the GDP per capita file **directly** from the URL given by the professor at Our World in Data. Q9 joins by ISO3 code and reports the dropout rate by continent for matched students. Run both questions with an active internet connection. The external GDP fetch was not independently verified from this offline workspace.

## GitHub

Track code and explanatory files in GitHub; do **not** commit the source student data or `.ipynb_checkpoints`. If using Git locally, run `git status` before pushing to check that `data/student_dropout_risk_2026.csv.gz` is ignored.

Data source: [Our World in Data — GDP per capita](https://ourworldindata.org/grapher/gdp-per-capita-worldbank).