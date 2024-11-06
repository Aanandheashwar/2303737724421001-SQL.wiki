# Inner join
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
![1000052018](https://github.com/user-attachments/assets/0efc3149-eb6e-42c1-85ad-ce8627e0155f)

# Left join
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
LEFT JOIN 
    departments d ON e.department_id = d.department_id;
![1000052019](https://github.com/user-attachments/assets/9118ea3c-5d34-4226-9aaf-98ba8aee9b71)

# Right join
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
RIGHT JOIN 
    departments d ON e.department_id = d.department_id;

![1000052020](https://github.com/user-attachments/assets/436059ae-3ef0-4b56-9236-5d7b7fd7ec56)
