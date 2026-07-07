# employee_attrition_analysis
End-to-end HR Attrition Analysis project using SQL, Python, Excel, and Power BI to identify key factors influencing employee turnover and provide data-driven business insights.

## SQL_script
### Query 1: attrition count 
#### Purpose
Count the total number of employees Left the company.
Source Table: employee_attrition
#### Query 
UPDATE employee_attrition
SET Attrition=
	CASE
		WHEN Attrition = 'Yes' THEN 1
        WHEN Attrition = 'No' THEN 0
	END ;
#### Result
- The organization has 237 employees who left and 1,233 employees who stayed.
- This indicates that the majority of employees remained with the company.

### Query 2: Percentage of attrition per department

#### Purpose
Calculate the percentage of people who left the company in each department
#### Query
CREATE VIEW department_attrition_summary AS
SELECT Department, 
	COUNT(*) AS Total_employee,
	SUM(Attrition) AS Employee_left,
    SUM(Attrition) *100/ count(*) AS Percentage_of_attrition_per_department
FROM employee_attrition
GROUP BY Department;

SELECT * FROM department_attrition_summary;

#### Result
- Sales department has the highest attrition rate
- Human resource department has the second highest attrition rate
- Indicates employee from this department leave more frequently

### Query 3: Average tenure in each department 

#### Purpose
To calculate the average Years the employee stays in company in each department
#### Query
CREATE VIEW average_tenure_by_department_summary AS
SELECT Department,
AVG(YearsAtCompany) AS tenure
FROM employee_attrition
GROUP BY Department
ORDER BY AVG(YearsAtCompany);

SELECT * FROM average_tenure_by_department_summary;
#### Result
- Sales and Human Resource department shows a tenure of 7 years
- Research & development department shows a tenure of 6 years
- Indicating sales and human resource department has a higher employee tenure







