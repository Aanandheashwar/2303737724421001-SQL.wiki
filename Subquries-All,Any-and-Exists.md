
![1000052038](https://github.com/user-attachments/assets/f3a51e0b-9a6b-4af2-a6c4-7fb680cff52a)
# All
SELECT first_name, last_name 
FROM employees 
WHERE salary > ALL (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'Sales')
);

![1000052036](https://github.com/user-attachments/assets/ea542b0a-44d2-4920-b181-f7a2ffcf426c)

#Any
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);
![1000052034](https://github.com/user-attachments/assets/bbaf979a-e7d1-4f1c-8d8a-961f9f9a2d39)


# Exists 
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);

