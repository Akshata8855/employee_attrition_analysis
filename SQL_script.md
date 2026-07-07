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
