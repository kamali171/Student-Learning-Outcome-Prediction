# Prompts Written to Build the Project

## Prompt: Student Learning Outcome Prediction

### Role
Act as a Python Data Analytics Trainer and help me build a beginner-friendly Student Learning Outcome Prediction project using Google Colab.

### Context

**Problem Statement: Student Learning Outcome Prediction**

Colleges want to identify students who may have low learning outcomes so that they can provide academic support at an early stage.

### Task

Build a simple Python-based student learning outcome assessment system.

### 1. Input Fields

Each student must have the following inputs:

- Name
- Attendance (%)
- Assignment Score
- Internal Marks
- Study Hours Per Week
- Previous CGPA

### 2. Input Validation

Create a Pydantic `BaseModel` class to define and validate all student input fields.

Validation rules:

- Attendance: 0–100
- Assignment Score: 0–100
- Internal Marks: 0–100
- Study Hours: 0–40
- Previous CGPA: 0–10

### 3. Demo Dataset Generation

- Generate 200 random demo student records using NumPy.
- Use `np.random.default_rng(42)` for reproducible data.
- Save the generated records in `students.json`.
- Avoid overwriting an existing dataset when rerunning the notebook.

### 4. Load and Validate JSON Data

- Load the input records from `students.json`.
- Clearly mark the loading operation as STEP 3.
- Validate every record using the Pydantic model.
- Convert the validated records into a Pandas DataFrame.

### 5. Learning Outcome Score Calculation

Calculate a score out of 100 using a weighted scoring formula.

Use the formula:

`(value / maximum value) × weight`

Use the following weights:

| Input | Maximum | Weight |
|---|---:|---:|
| Attendance | 100 | 20 |
| Assignment Score | 100 | 20 |
| Internal Marks | 100 | 30 |
| Study Hours | 40 | 10 |
| Previous CGPA | 10 | 20 |
| Total | | 100 |

Use NumPy clipping to keep each contribution within its specified weight.

### 6. Outcome Classification

Create three student outcome categories:

- Score below 50: LOW OUTCOME
- Score from 50 to below 70: MEDIUM OUTCOME
- Score 70 and above: HIGH OUTCOME

Add a `needs_support` column:

- YES: Score below 50
- NO: Score 50 and above

Sort the DataFrame by score in ascending order so that students with the lowest scores appear first.

### 7. Excel Export

Export the results into `learning_outcome_result.xlsx`.

Create four worksheets:

1. All Students
2. Low Outcome
3. Medium Outcome
4. High Outcome

### 8. Google Sheets Integration

- Use `gspread` to connect Google Colab with Google Sheets.
- Create a Google Sheet named `learning_outcome_result` if it does not exist.
- Reuse the same Google Sheet on subsequent executions.
- Clear and update the existing worksheet with the latest results.
- Share the sheet using "Anyone with the link can view".
- Explain that public sharing should only be used with synthetic demo data.

### 9. Power BI Integration

Generate and print a Google Sheets CSV export link.

Explain how to connect it in Power BI:

`Get Data → Web → Enter CSV URL → Anonymous`

Explain that the user must click Refresh in Power BI after updating the Google Sheets data.

### 10. Code Requirements

Use:

- Python
- NumPy
- Pandas
- JSON
- Pydantic
- gspread
- openpyxl

Additional requirements:

- Run the project in Google Colab.
- Do not use advanced machine learning libraries.
- Use only the required Pydantic class.
- Keep the code beginner-friendly and easy to modify.
- Use simple loops or list comprehensions only where necessary.
- Number the workflow steps using comments such as `# STEP 1`, `# STEP 2`, etc.
- Make the demo data reproducible.
- Verify that all three outcome categories are represented in the generated demo dataset.

### 11. Explanation Requirements

Explain:

- The complete workflow step by step.
- The purpose of every imported library.
- How Pydantic validates student information.
- How JSON stores and loads student records.
- How the weighted scoring formula works.
- How outcome categories are assigned.
- How Excel worksheets are generated.
- How Google Sheets is updated.
- How Power BI connects to the CSV export link.

### 12. Modification Instructions

Identify the exact lines to change when:

- Adding or removing an input field.
- Changing the maximum value of an input.
- Changing the weight of an input.
- Changing outcome classification thresholds.
- Changing the number of demo students.

### 13. Expected Output

Show:

- Total number of students processed.
- Number of students in Low Outcome.
- Number of students in Medium Outcome.
- Number of students in High Outcome.
- Generated Excel filename.
- Google Sheets URL.
- Power BI CSV export URL.

### 14. Testing Requirements

Before presenting the final code:

- Check that all 200 demo records are generated.
- Verify that JSON loading works.
- Verify that Pydantic validation works.
- Verify that the calculated scores remain between 0 and 100.
- Verify that all three outcome categories are represented.
- Verify that the Excel file contains four worksheets.
- Explain any Google Colab authentication steps.

### Expected Output Format

1. Step-by-step workflow explanation.
2. Complete Google Colab Python code with numbered steps.
3. Input validation explanation.
4. Table of input fields, maximum values, weights and formulas.
5. Google Sheets creation and sharing instructions.
6. Power BI connection instructions.
7. Power BI refresh instructions.
8. Exact code lines to modify inputs and weights.
9. Expected sample output with outcome counts.
