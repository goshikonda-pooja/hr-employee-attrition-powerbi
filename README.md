# hr-employee-attrition-powerbi
HR Employee Attrition Analysis and Interactive Dashboard using Power BI, Power Query and DAX.
[README.md](https://github.com/user-attachments/files/35795902/README.md)
# HR Employee Attrition Analysis Dashboard Using Power BI

## 1. Project Overview

This project analyzes employee attrition using the IBM HR Analytics Employee Attrition & Performance sample dataset. The objective is to explore workforce patterns, identify employee groups with higher observed attrition rates, and present key findings through an interactive Power BI dashboard.

The dashboard allows users to explore employee attrition by department, gender, job role, overtime status, and job satisfaction.

## 2. Project Objectives

- Analyze overall employee attrition.
- Calculate total employees, employees who left, and active employees.
- Compare attrition rates across departments.
- Examine attrition patterns by overtime status.
- Analyze employee attrition across job roles.
- Explore the relationship between job satisfaction ratings and attrition.
- Build an interactive dashboard with KPI cards, charts, and slicers.

## 3. Dataset Description

Dataset: IBM HR Analytics Employee Attrition & Performance sample dataset.

Original dataset size:
- 1,470 employee records
- 35 columns

The dataset includes information such as:
- Age
- Attrition
- Business Travel
- Department
- Education
- Gender
- Job Role
- Job Satisfaction
- Monthly Income
- OverTime
- Total Working Years
- Years at Company

The dataset is a sample analytics dataset and should not be interpreted as current employee records from an actual company's workforce.

## 4. Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV dataset

## 5. Data Preparation

The dataset was imported into Power BI and reviewed using Power Query.

Data preparation and validation included:
- Reviewing column names and data types.
- Checking the dataset structure.
- Reviewing missing values and duplicate records.
- Reviewing constant fields.
- Removing the constant columns EmployeeCount, Over18, and StandardHours.
- Preparing the table for analysis.

After removing the three constant columns, the analysis table contains 32 columns.

## 6. Key Performance Indicators

The dashboard includes the following KPIs:

| KPI | Result |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Active Employees | 1,233 |
| Attrition Rate | 16.12% |
| Average Age | 36.92 |
| Average Monthly Income | 6,502.93 |
| Average Tenure | 7.01 years |

## 7. DAX Measures

The following DAX measures were created:

### Total Employees

```DAX
Total_Employees =
DISTINCTCOUNT('HR_Attrition'[EmployeeNumber])
```

### Employees Left

```DAX
Employees_Left =
CALCULATE(
    [Total_Employees],
    'HR_Attrition'[Attrition] = "Yes"
)
```

### Active Employees

```DAX
Active_Employees =
CALCULATE(
    [Total_Employees],
    'HR_Attrition'[Attrition] = "No"
)
```

### Attrition Rate

```DAX
Attrition_Rate =
DIVIDE(
    [Employees_Left],
    [Total_Employees],
    0
)
```

### Average Age

```DAX
Average_Age =
AVERAGE('HR_Attrition'[Age])
```

### Average Monthly Income

```DAX
Average_Monthly_Income =
AVERAGE('HR_Attrition'[MonthlyIncome])
```

### Average Tenure

```DAX
Average_Tenure =
AVERAGE('HR_Attrition'[YearsAtCompany])
```

## 8. Dashboard Features

The Power BI dashboard includes:

### KPI Cards
- Total Employees
- Employees Left
- Active Employees
- Attrition Rate
- Average Tenure

### Charts
- Attrition Rate by Department
- Attrition Rate by Overtime
- Employees Left by Job Role
- Attrition Rate by Job Satisfaction

### Interactive Filters
- Department
- Gender
- Job Role

The slicers allow users to filter the dashboard and explore different employee groups.

## 9. Key Findings

### Overall Attrition
The dataset contains 1,470 employees, of whom 237 have an Attrition value of Yes. The overall attrition rate is 16.12%.

### Department Analysis
- Sales: 20.63%
- Human Resources: 19.05%
- Research & Development: 13.84%

Sales has the highest observed attrition rate among the three departments.

### Overtime Analysis
- Overtime = Yes: 30.53%
- Overtime = No: 10.44%

The overtime group has a higher observed attrition rate in this dataset.

### Job Satisfaction Analysis
- Rating 1: 22.84%
- Rating 2: 16.43%
- Rating 3: 16.52%
- Rating 4: 11.33%

The lowest job satisfaction rating group has the highest observed attrition rate.

### Job Role Analysis
Sales Representatives have an observed attrition rate of approximately 39.76%. Laboratory Technicians and Sales Executives also show notable numbers of employees who left.

## 10. Recommendations

- Review overtime patterns and workload distribution.
- Further investigate retention challenges in the Sales department.
- Explore employee feedback from lower job satisfaction groups.
- Review role-specific retention patterns.
- Use additional employee feedback and operational data before making workforce decisions.

These findings show associations in the sample dataset and do not establish that any single factor directly causes employee attrition.

## 11. Project Deliverables

- Power BI working file (.pbix)
- Final Power BI report (.pbix)
- PDF report export, if included
- Dataset CSV file
- Dashboard screenshots
- Project documentation

## 12. Project Disclaimer

This project uses a publicly available sample HR analytics dataset for learning and portfolio demonstration. It is not a live company HR system and does not represent current workforce data from IBM or any other employer.

## 13. Skills Demonstrated

- Data import
- Data preparation using Power Query
- Data validation
- DAX measures
- KPI development
- Data visualization
- Interactive dashboard development
- Business insight communication
