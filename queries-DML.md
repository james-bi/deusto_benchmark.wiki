_Note if you already know SQL to a good level and are confident with the presentation then skip this question. Instead please use your time to explore the data and answer this question:_

**Which sales person is the lowest performer? Please include their full name in your final query.**

# Exercise challenges with answers

## Simple select example
```sql
SELECT * FROM sale;
```

## Add in `ORDER BY` and `LIMIT`, get the top 10
```SQL
SELECT * FROM sale ORDER BY price DESC LIMIT 10;
```

## Start work on figuring out mathematical operators, simulate applying an exchange rate
```SQL
SELECT salesPerson, price * 1.05 AS priceGBP FROM sale;
```

## Logical operators, lets just work with 2018
```SQL
SELECT * FROM sale WHERE saleDate >= "2018-01-01" AND saleDate <= "2018-12-31" ORDER BY saleDate;
```

## Rewriting the previous query for better legibility using a `FUNCTION`
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 ORDER BY saleDate;
```

## Combine a `FUNCTION` and logical operators with `ORDER` to combine different functionalities of `SELECT`
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 AND price > 100000 ORDER BY saleDate;
```

## Using the `RAND` function to generate random numbers to return random records
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 AND price > 20000 AND price < 75000 AND RAND() < 0.1 ORDER BY saleDate;
```

## When combined with `IF` this can be used to randomly assign experimental groups easily
```SQL
SELECT car, customer, IF(RAND() < 0.1, "test", "control") experimentGroup FROM sale WHERE YEAR(saleDate) = 2018 AND price > 20000 AND price < 75000 ORDER BY experimentGroup DESC;
```

## Or figure out who won the competition
```SQL
SELECT customer FROM sale ORDER BY RAND() LIMIT 1;
```

## Use logic to assign customer genders
```SQL
SELECT name, IF(RIGHT(LOWER(name), 1) = 'a', 'female', IF(RIGHT(LOWER(name), 1) = 'o', 'male', 'check')) AS gender FROM customer ORDER BY gender;
```

## Easier to understand using `CASE`
```SQL
SELECT name, CASE RIGHT(LOWER(name), 1) WHEN 'a' THEN 'female' WHEN 'o' THEN 'male' ELSE 'check' END AS gender FROM customer ORDER BY gender;
```

## Basic aggregation `Function`s
```SQL
SELECT COUNT(id), MAX(price), MIN(price), AVG(price), SUM(price), SUM(price) / COUNT(id) AS avgCheck FROM sale;
```

## A basic `INNER JOIN`
```SQL
SELECT sale.car, sale.customer, CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, sale.price FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

## A basic `LEFT JOIN`
```SQL
SELECT * FROM
  sale
LEFT JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

## A basic `RIGHT JOIN`
```SQL
SELECT * FROM
  sale
RIGHT JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```
Why do all these queries return exactly the same results?

## `JOIN` combined with `FUNCTION` and mathematical operators to calculate comissions per sales person
```SQL
SELECT sale.car, sale.customer, CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, sale.price, sale.price * salesPerson.comission FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

## This can be expanded to include `GROUP BY` and reveal total comissions per sales person
```SQL
SELECT CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, SUM(sale.price * salesPerson.comission) AS totalComissions FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id
GROUP BY CONCAT(salesPerson.name, " ", salesPerson.surname);
```

## Why do the following queries give different results?
### `LEFT JOIN`
```SQL
SELECT * FROM
  sale
LEFT JOIN
  salesPersonCustomerContact
ON sale.customer = salesPersonCustomerContact.customer AND sale.saleDate = salesPersonCustomerContact.interactionDate;
```

### `RIGHT JOIN`
```SQL
SELECT * FROM
  sale
RIGHT JOIN
  salesPersonCustomerContact
ON sale.customer = salesPersonCustomerContact.customer AND sale.saleDate = salesPersonCustomerContact.interactionDate;
```

## `Join` across tables without formally defined relationships
Note the structure of the `on` clause allows visibility on which contacts resulted in sales
```SQL
SELECT salesPersonCustomerContact.salesPerson, COUNT(*) AS contacts, COUNT(sale.id) AS sales FROM
  salesPersonCustomerContact
LEFT JOIN
  sale
ON salesPersonCustomerContact.customer = sale.customer AND salesPersonCustomerContact.interactionDate = sale.saleDate
GROUP BY salesPersonCustomerContact.salesPerson;
```

## Expand the aggregations to reveal performance by sales person
```SQL
SELECT salesPersonCustomerContact.salesPerson, COUNT(*) AS contacts, COUNT(sale.id) AS sales, COUNT(sale.id) / COUNT(*) AS closingRatio, SUM(sale.price) AS revenue FROM
  salesPersonCustomerContact
LEFT JOIN
  sale
ON salesPersonCustomerContact.customer = sale.customer AND salesPersonCustomerContact.interactionDate = sale.saleDate
GROUP BY salesPersonCustomerContact.salesPerson
ORDER BY revenue DESC;
```

## Get a fuller picture including comissions, not just success rate
Now the data has been changed to information, make a decision - who is the lowest performer?
```SQL
SELECT salesPersonCustomerContact.salesPerson, salesPerson.name, salesPerson.surName, COUNT(*) AS contacts, COUNT(sale.id) AS sales, COUNT(sale.id) / COUNT(*) AS closingRatio, SUM(sale.price) AS revenue, SUM(sale.price * salesPerson.comission) AS comission FROM
  salesPersonCustomerContact
LEFT JOIN
  sale
ON salesPersonCustomerContact.customer = sale.customer AND salesPersonCustomerContact.interactionDate = sale.saleDate
LEFT JOIN
  salesPerson
ON salesPersonCustomerContact.salesPerson = salesPerson.id
GROUP BY salesPersonCustomerContact.salesPerson, salesPerson.name, salesPerson.surName
ORDER BY salesPerson DESC;
```

# Using `UPDATE` to add a recommended price per vehicle to help sales staff
## Add the column to `cars`
```SQL
ALTER TABLE cars ADD COLUMN rrp DECIMAL(8,2);
```

## Check it is present
```SQL
SELECT * FROM cars;
```

## Simple `UPDATE`, assign a single amount to all vehicles
```SQL
UPDATE cars 
SET rrp = 10000;
```

## Use a query to get average prices from previous sales
```SQL
SELECT car, AVG(price) FROM sale GROUP BY car;
```

## Update the price to a 10% increment on historical if the historical price is larger than 10000, otherwise leave the floor of 10000
```SQL
UPDATE cars A, (SELECT car, AVG(price) * 1.1 AS avgPrice FROM sale GROUP BY car) B
SET A.rrp = B.avgPrice
WHERE A.id = B.car AND B.avgPrice > 10000;
```

## Check results
```SQL
SELECT * FROM cars;
```