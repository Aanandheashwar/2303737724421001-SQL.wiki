CREATE VIEW employee_department_view AS
SELECT 
    e.id,
    e.first_name,
    e.last_name,
    e.email,
    e.hired_date,
    e.salary,
    d.department_name
FROM 
    employees e
INNER JOIN 
    departments d ON e.department_id = d.department_id;

SELECT * FROM employee_department_view;
![1000052022](https://github.com/user-attachments/assets/f4861df8-32aa-4a7d-b35c-39108107645a)
