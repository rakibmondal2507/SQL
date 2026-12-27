11. Create a users table with:
- user_id as an integer.
- username as a variable-length string of 50 characters.
- email as a variable-length string of 100 characters.
ans.

```sql 
CREATE TABLE users (
user_id INT NOT NULL,
username VARCHAR(50) NOT NULL,
email VARCHAR(100) 
)
```

12. Create a staff table where employee ID, employee name, and phone number cannot contain NULL values.
ans.
```sql
CREATE TABLE staff (
employee_id INT NOT NULL,
employee_name VARCHAR(100),
phone_number INT NOT NULL
)
```

13. Create a accounts table where account_id cannot be NULL, but date_of_birth can be NULL.
ans.
```sql
CREATE TABLE accounts (
account_id INT NOT NULL,
date_of_birth DATE
)
```

14. Create a library_members table. The member ID, member name, and phone number must be required. Date of birth is optional.
ans.
```sql
CREATE TABLE library_members (
member_id INT NOT NULL,
member_name VARCHAR(100) NOT NULL,
phone_number VARCHAR(50) NOT NULL,
date_of_birth DATE
)
```


15. Create a transactions table with:
- An integer transaction ID.
- A decimal transaction amount.
- A date for the transaction.
ans.
```SQL
CREATE TABLE transactions (
transaction_id INT NOT NULL,
transaction_amount DECIMAL(8,2) NOT NULL,
transaction_date DATE NOT NULL
)
```


16. Create a contacts table with a phone number that can store +91, spaces, and other special characters.



17. Create a products_inventory table where product name is required, but description is optional.



18. Create a table called teachers with a named primary key constraint on teacher_id.



19. Create a table called employees_details with a primary key on employee_id and NOT NULL constraints on first name and email.


20. Create a table called online_orders with a primary key constraint named PK_online_orders on order_id. Include customer name, order date, and total amount.
