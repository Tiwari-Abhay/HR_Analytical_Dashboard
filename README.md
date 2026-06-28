#  HR Analytics Dashboard -Power BI

An interactive HR Analytics Dashboard built in **Power BI** to analyze employee attrition, satisfaction, and workforce trends across departments.

---

 Repository Contents

| File | Description |

| `HR_analytics_bi.pbix` | Power BI dashboard file |
| `HR_Analytics_csv.csv` | Raw HR dataset (1,480 employee records, 38 columns) |
| `README.md` | Project documentation |

 Project Objective

To help HR teams identify the key factors driving employee attrition and make data-backed decisions to improve retention, satisfaction, and workforce planning.

---

 Dataset Overview

- Rows: 1,480 employees  
- Columns: 38 features  
- Source: Simulated HR dataset

 Key Columns

| Column | Description |
| `EmpID` | Unique Employee ID |
| `Age` / `AgeGroup` | Employee age and grouped category |
| `Attrition` | Whether the employee left (Yes/No) |
| `Department` | Research & Development, Sales, Human Resources |
| `JobRole` | Employee's job designation |
| `MonthlyIncome` / `SalarySlab` | Salary details |
| `JobSatisfaction` | Satisfaction score (1-4) |
| `EnvironmentSatisfaction` | Workplace satisfaction (1-4) |
| `OverTime` | Whether employee works overtime |
| `YearsAtCompany` | Total tenure at company |
| `PerformanceRating` | Annual performance rating |
| `WorkLifeBalance` | Work-life balance score (1-4) |

---

  Dashboard Highlights

- Overall Attrition Rate: 238 out of 1,480 employees (~16.08%)
- Department Breakdown: Attrition across R&D, Sales, and HR
- KPIs: Total employees, active employees, attrition count, average age
- Visuals: Attrition by age group, gender, salary slab, job role, education field, and years at company
- Filters Department slicer for dynamic cross-filtering

---

    Tools & Technologies

- Power BI Desktop Dashboard development
- Power Query Data cleaning and transformation
- DAX Custom measures and KPIs
- Microsoft Excel / CSV Data source

---

 How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/Tiwari-Abhay/hr-analytics-dashboard.git
   ```

2. Open the dashboard
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `HR_analytics_bi.pbix` in Power BI Desktop

3. Explore the data
   - Use department slicers to filter views
   - Hover over charts for detailed tooltips
   - The CSV file can be explored in Excel or Python independently

---

Dashboard Preview



---

Author

Abhay Tiwari 
 [abhaytiwari2091@gmail.com](mailto:abhaytiwari2091@gmail.com)  
[LinkedIn](https://www.linkedin.com/in/abhay-tiwari-a07623302)  
 [GitHub](https://github.com/Tiwari-Abhay)

License

This project is open source and available under the [MIT License](LICENSE).
