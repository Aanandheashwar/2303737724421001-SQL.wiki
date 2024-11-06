CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10, 2),
    hired_date DATE
);
INSERT INTO employees (first_name, last_name, email, salary,hired_date) 
VALUES 
    ('Aanandh', 'eshwar', 'aanandheshwar@gmail.com', 60000.00,"2024-10-30"),
    ('vineeth', 'sai', 'vineethsai@gmail.com', 55000.00,"2024-10-30"),
    ('Akash', 'gowtham', 'akashgowtham@gmail.com',70000,"2024-10-29");
    select * from employees;
    
![1000051999](https://github.com/user-attachments/assets/a6c2112f-cc34-44ed-a8d1-7f6bfcf77a4e)
