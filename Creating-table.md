CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10, 2)
);
INSERT INTO employees (first_name, last_name, email, salary) 
VALUES 
    ('Aanandh', 'eshwar', 'aanandheshwar@gmail.com', 60000.00),
    ('vineeth', 'sai', 'vineethsai@gmail.com', 55000.00),
    ('Akash', 'gowtham', 'akashgowtham@gmail.com',70000);
Select * from employees;

![1000051997](https://github.com/user-attachments/assets/0a1d7696-c647-4299-8892-7b6c95b6aa9f)
