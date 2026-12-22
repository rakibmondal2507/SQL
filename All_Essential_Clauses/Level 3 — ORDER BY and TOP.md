21. Display all customers sorted by score from lowest to highest.
```sql
    select * 
    from customers
    order by score asc
```

22. Display all customers sorted by score from highest to lowest.
```sql
    select * 
    from customers
    order by score desc
```

23. Display customers sorted by country alphabetically.
```sql
    select * 
    from customers
    order by country asc
```

24. Display customers sorted by country and then by score in descending order.
```sql
    select * 
    from customers
    order by country, score desc
```

25. Retrieve only the first three records from the customers table using TOP.
```sql
    select top 3 * 
    from customers
```

26. Find the three customers with the highest scores.
```sql
    select top 3 * 
    from customers
    order by score desc
```

27. Find the two customers with the lowest scores.
```sql
select top 2 * 
from customers
order by score asc
```

28. Retrieve the two most recent orders from the orders table.
```sql
select top 2 * 
from orders
order by order_date desc
```

29. A business wants to see the customer with the highest score. Write a query that returns only one customer.
```sql
select top 1 * 
from customers
order by score desc
```

30. A query is supposed to return the three highest-scoring customers, but it returns three arbitrary records. Fix it:
```sql
SELECT TOP 3 *
FROM customers;
```
ans. 
```sql
SELECT TOP 3 *
FROM customers
order by score desc;
```
