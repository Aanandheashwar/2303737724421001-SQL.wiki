

# All
SELECT first_name, last_name 
FROM employees 
WHERE salary > ALL (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'Sales')
);
![1000052034](https://github.com/user-attachments/assets/76211f2c-7707-4c14-8802-0074ecc22d44)



# Any
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);

![1000052036](https://github.com/user-attachments/assets/59a432ae-60b6-438d-b4a0-d8f0ceff4f55)



# Exists 
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);

![1000052038](https://github.com/user-attachments/assets/0f3186e9-e984-4722-9cc4-594de1d77c80)
