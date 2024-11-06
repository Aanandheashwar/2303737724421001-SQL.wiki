
![1000052007](https://github.com/user-attachments/assets/9c9ebd10-05c8-417e-ad45-c89b612f5594)
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    hired_date DATE,
    salary DECIMAL(10, 2),
    department_id int
);


INSERT INTO employees (first_name, last_name, email, salary, hired_date, department_id)
VALUES 
    ('Aanandh', 'eswar', 'aanandheswar@gmail.com', 50000.00, '2023-01-01', 1),
    ('vineeth', 'Sai', 'vineethsai@gmail.com', 60000.00, '2023-02-15', 2),
    ('akash', 'gowtham', 'akashgowtham@gmail.com', 55000.00, '2023-03-10', 3);
  
 
SELECT hired_date, SUM(salary) AS total_salary
FROM employees
GROUP BY hired_date
HAVING total_salary > 10000;