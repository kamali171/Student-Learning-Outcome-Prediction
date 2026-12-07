Prompts Written to Build the Project
Prompt: Student Learning Outcome Prediction
Role:
Act as a Python data analytics trainer and help me build a simple Student Learning Outcome Prediction project in Google Colab.

Context:
Problem statement: STUDENT LEARNING OUTCOME PREDICTION. Colleges want to identify students whose learning outcome is low so they can be supported early.

Task:
Write simple Python code for Google Colab using only NumPy, Pandas, JSON, and Pydantic.

Inputs per student:

Name

ATTENDANCE (%)

ASSIGNMENT SCORE

INTERNAL MARKS

STUDY HOURS PER WEEK

PREVIOUS CGPA

Requirements:

Create a Pydantic class that defines and validates every input field.

Generate 200 random demo students with NumPy and save them to students.json.

Load the input from students.json in a clearly marked step, so I can see which line loads the input.

Calculate a score out of 100 with one simple line per input:

python
value / maximum * weight
Tell me the weights and maximums.

Create 3 categories:

Below 50 = LOW OUTCOME

50 to 69 = MEDIUM OUTCOME

70 and above = HIGH OUTCOME

Add a flag column for students who need support.

Sort by score so the weakest students are first.

Save an Excel file with 4 sheets:

All Students

Low Outcome

Medium Outcome

High Outcome

Write the same table into a Google Sheet using gspread.

Use the same Google Sheet every run, so the link never changes.

Share it as “Anyone with the link can view.”

Print a CSV export link for Power BI.

Number the steps in comments:

python
# STEP 1
# STEP 2
# STEP 3
Keep the code very simple, with no loops or classes beyond the Pydantic class.

Constraints:

Use only NumPy, Pandas, JSON, Pydantic, gspread, and openpyxl.

Run the project in Google Colab.

Do not use advanced machine learning libraries.

Do not use loops or classes other than the required Pydantic class.

Keep the code simple and easy to edit by hand.

Make the demo data spread across all 3 outcome categories.

Test the code before giving it to me.

Explain the workflow step by step.

Explain how to connect the printed link in Power BI using:

text
Get Data > Web > Anonymous
Explain that I must click Refresh in Power BI after changing the code.

Explain which line to change to swap an input or weight.

Output format:

Step-by-step workflow explanation.

Complete Google Colab Python code with STEP 1, STEP 2, STEP 3, and so on.

A table showing inputs, maximum values, weights, and formulas.

Instructions to create and share the Google Sheet.

Instructions to connect the printed CSV link in Power BI.

Instructions to refresh Power BI after changing the code.

A list of exact lines to change for swapping an input or weight.

Expected sample output showing the number of students in each outcome category.
