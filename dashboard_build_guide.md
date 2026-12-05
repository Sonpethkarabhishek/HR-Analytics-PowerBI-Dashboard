# Power BI Dashboard Build Guide – HR Analytics

## Dataset note
`hr_data.csv` is a synthetic practice dataset. It does not represent actual employees or any real company.

## Import
1. Open Power BI Desktop.
2. Select Home > Get Data > Text/CSV.
3. Choose `hr_data.csv`, then Load.
4. Confirm data types: employee_id, department, gender, location, attrition are text; numeric fields are whole numbers.

## Suggested one-page dashboard
Title: HR Workforce Overview

Top KPI cards:
- Employee Count
- Average Salary
- Average Performance
- Attrition Rate

Charts:
- Clustered column: Employee Count by Department
- Donut: Attrition Yes/No
- Bar: Average Salary by Department
- Column: Average Training Hours by Department
- Scatter: Experience Years vs Performance Rating

Slicers:
- Department
- Location
- Gender

## DAX
Copy measures from `dashboard_measures.dax` into Power BI using Modeling > New measure. If your table is not named `HR`, rename it or change the table reference in the DAX.

## Design tips
Use a consistent font, clear chart titles, limited colours, aligned visuals and readable labels. Avoid overcrowding the page.

## What to say in an interview
"I created an HR analytics dashboard using a sample dataset. It helps explore workforce size, department distribution, salary, training and attrition. I used KPI cards, charts and slicers so a user can filter the information by department and location."

## Native PBIX file
A `.pbix` is authored and saved by Power BI Desktop. This package includes the dataset, measures and exact build instructions, but not a fabricated PBIX file. Build the dashboard in Power BI Desktop and save it as `HR_Analytics_Dashboard.pbix`.
