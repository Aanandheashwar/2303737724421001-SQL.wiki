CREATE TABLE departments (
    department_id INT AUTO_INCREMENT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10, 2),
    hired_date DATE,
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

INSERT INTO departments (department_name) VALUES ('Sales'), ('Engineering'), ('HR');


INSERT INTO employees (first_name, last_name, email, salary, hired_date, department_id)
VALUES 
    ('Aanandh', 'eswar', 'aanandheswar@gmail.com', 50000.00, '2023-01-01', 1),
    ('vineeth', 'Sai', 'vineethsai@gmail.com', 60000.00, '2023-02-15', 2),
    ('akash', 'gowtham', 'akashgowtham@gmail.com', 55000.00, '2023-03-10', 3);
    select * from departments;
    select * from employees;