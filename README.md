# Student Learning Outcome Prediction

Identify students who may have low learning outcomes so that they can receive timely academic support.

This project uses Python for student performance analysis and Power BI for interactive visualization. It was developed using Google Colab as part of a training task.

> Developed under the guidance of trainer **Priya Dharshini**.

## Problem Statement

Colleges need a way to identify students who may be struggling academically based on their attendance, assignments, internal marks, study hours, and previous CGPA.

This project calculates a weighted learning outcome score out of 100 and classifies students into **Low, Medium, and High outcome** categories. It also identifies students who may need additional academic support.

## Features

- Student data handling using JSON
- Input validation using Pydantic
- 200 reproducible demo student records
- Weighted learning outcome score out of 100
- Low, Medium, and High outcome classification
- `needs_support` indicator for students with low outcomes
- Excel report with separate sheets for each outcome category
- Google Sheets integration
- Power BI dashboard with KPI cards, charts, and slicers

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Demo data generation and numerical calculations |
| Pandas | Data processing and analysis |
| JSON | Student data storage |
| Pydantic | Input validation |
| Google Colab | Development and execution |
| gspread | Google Sheets integration |
| openpyxl | Excel file handling |
| Power BI | Data visualization |

## Project Workflow

```mermaid
flowchart TD
    A[Student JSON Data] --> B[Pydantic Validation]
    B --> C[Pandas DataFrame]
    C --> D[Weighted Score Calculation]
    D --> E[Outcome Classification]
    E --> F[Excel Report]
    E --> G[Google Sheets]
    G --> H[Power BI Dashboard]
```

## Student Input Parameters

Each student record contains a name and five numerical inputs.

| Input | Valid Range |
|---|---:|
| Attendance | 0–100 |
| Assignment Score | 0–100 |
| Internal Marks | 0–100 |
| Study Hours per Week | 0–40 |
| Previous CGPA | 0–10 |

Pydantic validates the input values before they are processed.

## Learning Outcome Scoring

The project uses a weighted scoring system to calculate a score out of 100.

| Parameter | Maximum Value | Weight |
|---|---:|---:|
| Attendance | 100 | 20 |
| Assignment Score | 100 | 20 |
| Internal Marks | 100 | 30 |
| Study Hours | 40 | 10 |
| Previous CGPA | 10 | 20 |
| **Total** | | **100** |

Each parameter is normalized against its maximum value and multiplied by its assigned weight.

### Outcome Classification

| Score | Outcome | Interpretation |
|---|---|---|
| Below 50 | Low Outcome | Needs additional support |
| 50–69 | Medium Outcome | Has scope for improvement |
| 70 and above | High Outcome | Performing well according to the scoring rules |

Students with scores below 50 are marked as `needs_support = Yes`.

*Note: The weights and classification thresholds are predefined project rules. They are not validated academic standards.*

## Repository Structure

```text
Student-Learning-Outcome-Prediction/
│
├── Student_Learning_Outcome_Prediction.ipynb
├── Project_Prompt.md
├── students.json
├── learning_outcome_result.xlsx
├── Student Learning Outcome Prediction.pbix
├── student_learning_outcome.png
└── README.md
```

## How to Run

### Using Google Colab

1. Open the [project notebook](Student_Learning_Outcome_Prediction.ipynb).
2. Click **Open in Colab** or download the notebook and upload it to Google Colab.
3. Upload `students.json` to the Colab working directory if it is not already available.
4. Run the notebook cells in order.
5. Complete Google authentication when prompted for Google Sheets access.
6. The notebook processes the student records and generates the Excel report.
7. It updates the Google Sheet and prints the Power BI CSV connection link.

### Demo Dataset

The repository includes 200 randomly generated demo student records.

[View students.json](students.json)

The notebook uses a fixed random seed (`42`) to make demo data generation reproducible when a new dataset is created.

To use your own data, replace the contents of `students.json` with records following this format:

```json
[
  {
    "name": "Arun",
    "attendance": 88,
    "assignment_score": 75,
    "internal_marks": 70,
    "study_hours": 14,
    "previous_cgpa": 8.1
  }
]
```

Ensure that all values follow the validation ranges.

## Power BI Dashboard

The processed student data is connected to Power BI through a Google Sheets CSV export link.

1. Run the notebook and copy the generated **POWER BI LINK**.
2. Open Power BI Desktop.
3. Select **Get Data → Web**.
4. Paste the CSV link.
5. Select Anonymous authentication if prompted.
6. Load the data.
7. Refresh the report after updating the Google Sheet.

### Dashboard Preview

![Student Learning Outcome Power BI Dashboard](student_learning_outcome.png)

### Dashboard Visualizations

| Visualization | Purpose |
|---|---|
| KPI Cards | Total students, average score, students needing support |
| Donut Chart | Distribution of outcome categories |
| Clustered Bar Chart | Average performance across student parameters |
| Gauge | Average score against a target of 70 |
| Scatter Chart | Attendance compared with learning outcome score |
| Column Chart | Distribution of student scores |
| Table | Details of students with low outcomes |
| Slicer | Filter by outcome category |

[View Power BI Dashboard File](Student%20Learning%20Outcome%20Prediction.pbix)

## Important Notes

- This project uses randomly generated demo data, not real student records.
- The scoring system is rule-based. It does not currently use a trained machine learning model.
- The weights and thresholds are predefined assumptions and should be evaluated before real academic use.
- The Google Sheet is configured for link-based viewing. Do not upload confidential student information.
- Never upload API keys, passwords, or sensitive personal information to a public repository.

## Future Improvements

- Train a machine learning model such as Logistic Regression or Random Forest using suitable historical academic data.
- Include additional parameters such as quiz scores, class participation, and library usage.
- Identify individual areas where students need improvement.
- Evaluate the scoring method against actual academic outcomes.
- Improve the dashboard with additional performance insights.

## Acknowledgement

Thank you to **Priya Dharshini** for the guidance and support during the training.

## Author

**Kamali K**  
B.Tech Artificial Intelligence and Data Science

[GitHub Profile](https://github.com/kamali171)
