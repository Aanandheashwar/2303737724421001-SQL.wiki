

# All
SELECT first_name, last_name 
FROM employees 
WHERE salary > ALL (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'Sales')
);

![Uploading 1000052034.jpg…]()


# Any
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);




# Exists 
SELECT first_name, last_name 
FROM employees 
WHERE salary > ANY (
    SELECT salary 
    FROM employees 
    WHERE department_id = (SELECT department_id FROM departments WHERE department_name = 'HR')
);

![1000052038](https://github.com/user-attachments/assets/0f3186e9-e984-4722-9cc4-594de1d77c80)
