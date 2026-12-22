11. Retrieve customers whose score is greater than 500.
``` sql
select first_name, score
from customers
where score > 500
```

12. Retrieve customers whose score is less than 500.
``` sql
select first_name, score
from customers
where score<500
```
13. Retrieve customers whose score is exactly 500.
    ```sql
    select first_name, score
    from customers
    where score = 500
    ```

14. Retrieve customers whose score is not equal to zero.
  ``` sql
  select first_name, score
  from customers
  where score != 0
  ```
  
15. Retrieve customers who belong to Germany.
```sql
    select first_name, country
    from customers
    where country = 'Germany'
```

16. Retrieve customers who do not belong to the USA.
```sql
    select first_name, country
    from customers
    where country != 'USA'
```

17. Retrieve only the names and scores of customers whose score is greater than 400.
```sql
    select first_name, score
    from customers
    where score > 400
```

18. A business wants to exclude customers with a score of zero. Write a query that returns the remaining customers' names, countries, and scores.
```sql
    select first_name, countries, scores
    from customers
    where score != 0
```

19. A query returns all customers when you expected only German customers. Find and fix the mistake:
    ``` sql
        SELECT *
        FROM customers
        WHERE country = Germany;
    ```

    ANS. Mistakes in here - "WHERE country = Germany", Germany is a string so string should ''(single comma cotation)

```sql
    SELECT *
    FROM customers
    WHERE country = 'Germany';
```

20. A business wants to see customers with scores below 600, but the query below returns the wrong result. Correct it.
``` sql
    SELECT *
    FROM customers
    WHERE score > 600;
```
ans. 
``` sql
    SELECT *
    FROM customers
    WHERE score < 600;
```
