# Student Dropout Risk Analysis — 2026

Foundations of Computer Science — Jupyter Notebook project.

## Files

- `student_dropout_analysis_2026.ipynb`: code and saved results for all nine questions.
- `requirements.txt`: Python packages needed to run the notebook.
- `.gitignore`: excludes local student data and Jupyter checkpoints from Git commits.
- `data/README.txt`: instructions for where to place the original dataset.

## How to run

1. Download `student_dropout_risk_2026.csv.gz` from the course dataset link and put it into the `data` folder. Keep the `.gz` extension.
2. In the project folder run `python -m pip install -r requirements.txt`.
3. Start JupyterLab with `python -m jupyterlab`.
4. Open `student_dropout_analysis_2026.ipynb`, then choose **Kernel -> Restart Kernel and Run All Cells**.
5. Questions 8 and 9 download the external GDP data directly from Our World in Data, so internet access is required.

## Saved run

The notebook contains saved outputs from an execution using the provided 100,000-student dataset. Those outputs include 197 students matching the Question 1 filter and zero rows violating Question 4's unit-total condition. The GDP data yielded 199 country-level records in that saved run. Because GDP is downloaded at runtime, future outputs may change when the source is updated.

## Sources and privacy

- Student dataset: course-provided `student_dropout_risk_2026.csv.gz`.
- GDP per capita: [Our World in Data](https://ourworldindata.org/grapher/gdp-per-capita-worldbank).

The raw student dataset is intentionally not included in this archive or tracked by Git.