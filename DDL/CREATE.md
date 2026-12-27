1. Create an empty table called new_employees with these columns:
- employee_id
- first_name
- last_name
- salary
Ans.
```sql
create table new_employees (
	employee_id INT PRIMARY KEY,
	first_name varchar(50),
	last_name varchar (50),
	salary DECIMAL(10,2)
)
```

2. Create a table called students with columns student_id, student_name, and birth_date.
Ans.
```sql
CREATE TABLE students (
	student_id int primary key,
	student_name varchar(100),
	birth_date date
)
```

3. Create a table called products with columns:
- product_id
- product_name
- price
- manufacture_date
ans.
```sql
CREATE TABLE products (
product_id INT NOT NULL,
product_name VARCHAR(100) NOT NULL,
price INT,
manufacture_date date
CONSTRAINT pk_products PRIMARY KEY (product_id)
)
```

4. Create a table called departments with department_id and department_name.
ans.

```sql
CREATE TABLE departments
(	
	department_id INT NOT NULL,
	department_name VARCHAR(100) NOT NULL
)
```


5. Create a table called books with book_id, title, author, and publication_date.
ans.

```sql
CREATE TABLE books (
book_id INT NOT NULL,
title VARCHAR(100) NOT NULL,
author VARCHAR(50) NOT NULL,
publication_date DATE,
CONSTRAINT pk_books PRIMARY KEY (book_id)
)
```

6. Create a table called mobile_phones with columns for model name, brand, price, and release date.
ans.

```sql
CREATE TABLE mobile_phones (
model_name VARCHAR(100),
brand VARCHAR(50),
price INT,
release_date DATE
)
```

7. Create a table called customers_backup with customer ID, name, email, and phone number.
ans.

```sql
CREATE TABLE customers_backup (
customer_id INT NOT NULL,
name VARCHAR(100) NOT NULL,
email VARCHAR(100),
phone VARCHAR(50) NOT NULL,
CONSTRAINT pk_customers_backup PRIMARY KEY (customer_id)
)
```


8. Create a table called courses with course ID, course name, and duration in months.
ans.

```sql
CREATE TABLE courses (
course_id INT NOT NULL,
course_name VARCHAR(100) NOT NULL,
course_duration INT NOT NULL,
CONSTRAINT pk_courses PRIMARY KEY (course_id)
)
```

9. Create a table called payments with payment ID, payment amount, and payment date.
ans.

```sql
CREATE TABLE payments (
payment_id INT NOT NULL,
payment_amount INT NOT NULL,
payment_date DATE NOT NULL,
CONSTRAINT pk_payments PRIMARY KEY (payment_id)
)
```

10. Create a table called vehicles with vehicle ID, registration number, brand, and manufacturing year.
ans. 
```sql
CREATE TABLE vehicles (
vehicle_id INT NOT NULL,
registration_number VARCHAR(100) NOT NULL UNIQUE,
brand VARCHAR(50) NOT NULL,
manufacturing_year SMALLINT,
CONSTRAINT pk_vehicles PRIMARY KEY (vehicle_id)
)
```
