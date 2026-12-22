1. Retrieve all columns and all records from the customers table.

``` sql

select * 
from customers

```

2.  Retrieve only first_name and score from the customers table.
```sql
select first_name, score
from customers
```

3. Retrieve customer_id, first_name, and country in that exact column order.
```sql
select id, first_name, country
from customers
```

4.Retrieve all columns from the orders table.
```sql
select * from orders
```

5. Write a query that displays customer names and countries. Make sure the output contains only these two columns.
```sql
select first_name, country
from customers
```
6. Write a query to display customer names and scores. Give the score column the alias customer_score.
```sql
select first_name, score as cuustomer_score
from customers
```

7. Write a query with an inline comment explaining what the query does.
```sql
select first_name , country
from customers -- shows customer's first name and his country.
```

8. Write a query with a multiline comment explaining the purpose of the query.
```sql
select country, sum(score) as total_score 
from customers
group by country 
/* shows each countries total scores as total_score column
```

9. Write a query that retrieves the same three columns in a different order: score, first_name, country.
```sql
select score, first_name, country
from customers
```

10. Debug this query. Identify and fix the syntax error:
```sql
    SELECT
    first_name,
    country,
    score,
FROM customers;
```
There is comma , before FROM clause. That causes syntax error.
