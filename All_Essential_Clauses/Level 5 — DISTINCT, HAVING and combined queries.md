41. Retrieve a list of unique countries from the customers table.
```sql
select distinct country
from customers
```

42. Retrieve unique combinations of country and score.
```sql
select distinct country , score
from customers
```

43. Find the average score for each country, excluding customers with a score of zero. Return only countries whose average score is greater than 430.


44. Find the total score for each country, but include only countries with a total score greater than 500. Display the country and total score.


45. Retrieve the top two customers with the highest scores, but display only their names and scores.


46. Find the number of customers in each country. Display only countries that have more than one customer.


47. Retrieve the two customers with the lowest scores, displaying only their names, countries, and scores.


48. Write a query that retrieves the unique countries and sorts them alphabetically.


49. A business wants a report showing each country's average score, excluding zero-score customers. Display only countries with an average score above 400, sorted by average score from highest to lowest.


50. Final challenge: Create a report with the following requirements:
- Exclude customers whose score is zero.
- Group the remaining customers by country.
- Calculate the total score and average score for each country.
- Return only countries whose average score is greater than 400.
- Sort the final result by average score in descending order.
