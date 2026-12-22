31. Calculate the total score of all customers using SUM().
```sql
SELECT SUM(score) as total_score
FROM customers
```

32. Calculate the average score of all customers using AVG().
```sql
SELECT AVG(score) as average_score
FROM customers
```

33. Count the total number of customers using COUNT().
```sql
SELECT COUNT(id) as total_customers
FROM customers
```

34. Find the average score for each country.
```sql
SELECT country, AVG(score) as avg_score
FROM customers
GROUP BY country
```

35. Find the total score for each country.
```sql
SELECT country, SUM(score) as total_score
FROM customers
GROUP BY country
```

36. Count how many customers belong to each country.
```sql
SELECT country,	COUNT(id) as total_customers
FROM customers
GROUP BY country
```

37. Find the highest score and lowest score in the customers table using aggregate functions.
```sql
SELECT MAX(score) as highest_score,	MIN(score) as lowest_score
FROM customers
```

38. Display each country's average score, but exclude customers whose score is zero before calculating the average.
```sql
select country, avg(score) as avg_score 
from customers
where score != 0
group by country
```

39. A business wants to see countries whose total customer score is greater than 800. Write the query.
```sql
select country, sum(score) as total_score 
from customers
group by country
having sum(score) > 800
```

40. A business wants to see countries whose average customer score is greater than 400. Write the query.
```sql
select country, avg(score) as avg_score 
from customers
group by country
having avg(score) > 400
```
