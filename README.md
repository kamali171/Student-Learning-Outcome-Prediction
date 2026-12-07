# Student Learning Outcome Prediction

Identify students whose **learning outcome is low**, so they can be supported early. Built with simple Python in Google Colab and visualized in Power BI.

> Developed as a training task under the guidance of trainer **Priya Dharshini**.

## Problem Statement

Colleges want to know which students are likely to have a weak learning outcome, based on how they attend, study and perform. This project scores every student out of 100 and sorts them into **Low, Medium and High outcome** groups, so teachers can focus support where it is needed most.

## Features

- 5 inputs per student: **Attendance, Assignment Score, Internal Marks, Study Hours per week, Previous CGPA**
- Input validation with Pydantic
- Learning outcome score out of 100
- Low / Medium / High outcome categories and a `needs_support` flag
- Excel output with one sheet per category
- Google Sheet that updates every run, with a link for Power BI
- Power BI dashboard with KPI cards, charts and slicers

## Tech Stack

| Tool | Use |
|---|---|
| Python | Main language |
| NumPy | Demo data, scoring, categories |
| Pandas | Data table and Excel export |
| JSON | Student input data |
| Pydantic | Input validation |
| Google Colab | Run the code |
| Google Sheets (gspread) | Link between Colab and Power BI |
| Power BI | Dashboard |

## Workflow

```mermaid
flowchart LR
    A[Student data JSON] --> B[Pydantic validation]
    B --> C[Pandas table]
    C --> D[Score out of 100]
    D --> E[Outcome category]
    E --> F[Excel file]
    E --> G[Google Sheet]
    G --> H[Power BI dashboard]
```

## How the Score Works

Each input is divided by its maximum value and multiplied by its weight:

| Input | Maximum | Weight |
|---|---|---|
| Attendance (%) | 100 | 20 |
| Assignment Score | 100 | 20 |
| Internal Marks | 100 | 30 |
| Study Hours per week | 40 | 10 |
| Previous CGPA | 10 | 20 |

The weights add up to 100, so the final score is out of 100. The weights and cutoffs are starting values and can be changed.

| Score | Outcome | Meaning |
|---|---|---|
| Below 50 | Low outcome | Needs support |
| 50 to 69 | Medium outcome | Can improve |
| 70 and above | High outcome | On track |

## Project Files

```
.
├── Student Learning Outcome Prediction.py   # Full Colab code
└── README.md
```

## How to Run (Google Colab)

1. Open Google Colab and create a new notebook.
2. Paste the code from `Student Learning Outcome Prediction.py` and run it.
3. Allow Google access when Colab asks (needed for the Google Sheet step).
4. The code creates 200 demo students, calculates scores and outcomes, saves `learning_outcome_result.xlsx`, fills a Google Sheet and prints a **POWER BI LINK**.

To use your own data, delete STEP 2 in the code and upload a `students.json` file in this format:

```json
[
  {"name": "Arun", "attendance": 88, "assignment_score": 75, "internal_marks": 70, "study_hours": 14, "previous_cgpa": 8.1}
]
```

## Connect to Power BI

1. Copy the `POWER BI LINK` printed by Colab.
2. In Power BI Desktop, go to **Get Data → Web**, paste the link, choose **Anonymous** and click **Load**.
3. After changing and rerunning the Colab code, click **Refresh** in Power BI to see the new data.

## Dashboard

| Visual | Columns used |
|---|---|
| Cards | Count of `name`, average `score`, count of `needs_support = Yes` |
| Donut chart | `outcome` and count of `name` |
| Clustered bar chart | `outcome` against average `attendance`, `assignment_score`, `internal_marks` |
| Gauge | Average `score` with a target of 70 |
| Scatter chart | `attendance` against `score`, coloured by `outcome` |
| Column chart | `score` in bins of 10 against count of `name` |
| Table | Students with Low outcome: `name`, `attendance`, `internal_marks`, `score` |
| Slicers | `outcome` |

## Important Notes

- The data in this project is **randomly generated demo data**, not real students.
- The Google Sheet is shared as "anyone with the link can view", so do not use real student data with it.
- Do not upload real student data or any API tokens to a public repository.

## Future Improvements

- Train a machine learning model (Logistic Regression or Random Forest) on real historical results
- Add more inputs such as participation, library usage and quiz scores
- Suggest specific improvement areas for each student

## Acknowledgement

Thank you to **Priya Dharshini** for the guidance during the training.

## Author

Kamali, B.Tech Artificial Intelligence and Data Science
