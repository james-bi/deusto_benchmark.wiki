# Exercise challenges with answers

##
```sql
SELECT * FROM sale;
```

##
```SQL
SELECT * FROM sale ORDER BY price DESC LIMIT 10;
```

##
```SQL
SELECT salesPerson, price * 1.05 AS priceGBP FROM sale;
```

##
```SQL
SELECT * FROM sale WHERE saleDate >= "2018-01-01" AND saleDate <= "2018-12-31" ORDER BY saleDate;
```

##
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 ORDER BY saleDate;
```

##
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 AND price > 100000 ORDER BY saleDate;
```

##
```SQL
SELECT * FROM sale WHERE YEAR(saleDate) = 2018 AND price > 20000 AND price < 75000 AND RAND() < 0.1 ORDER BY saleDate;
```

##
```SQL
SELECT car, customer, IF(RAND() < 0.1, "test", "control") experimentGroup FROM sale WHERE YEAR(saleDate) = 2018 AND price > 20000 AND price < 75000 ORDER BY experimentGroup DESC;
```

##
```SQL
SELECT customer FROM sale ORDER BY RAND() LIMIT 1;
```

##
```SQL
SELECT name, IF(RIGHT(LOWER(name), 1) = 'a', 'female', IF(RIGHT(LOWER(name), 1) = 'o', 'male', 'check')) AS gender FROM customer ORDER BY gender;
```

##
```SQL
SELECT name, CASE RIGHT(LOWER(name), 1) WHEN 'a' THEN 'female' WHEN 'o' THEN 'male' ELSE 'check' END AS gender FROM customer ORDER BY gender;
```

##
```SQL
SELECT COUNT(id), MAX(price), MIN(price), AVG(price), SUM(price), SUM(price) / COUNT(id) AS avgCheck FROM sale;
```

##
```SQL
SELECT sale.car, sale.customer, CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, sale.price FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

##
```SQL
SELECT * FROM
  sale
LEFT JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

##
```SQL
SELECT * FROM
  sale
RIGHT JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

##
```SQL
SELECT sale.car, sale.customer, CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, sale.price, sale.price * salesPerson.comission FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id;
```

##
```SQL
SELECT CONCAT(salesPerson.name, " ", salesPerson.surname) salesPersonFullName, SUM(sale.price * salesPerson.comission) AS totalComissions FROM
  sale
INNER JOIN
  salesPerson
ON sale.salesPerson = salesPerson.id
GROUP BY CONCAT(salesPerson.name, " ", salesPerson.surname);
```

##
```SQL
SELECT * FROM
  sale
LEFT JOIN
  salesPersonCustomerContact
ON sale.customer = salesPersonCustomerContact.customer AND sale.saleDate = salesPersonCustomerContact.interactionDate;
```

##
```SQL
SELECT * FROM
  sale
RIGHT JOIN
  salesPersonCustomerContact
ON sale.customer = salesPersonCustomerContact.customer AND sale.saleDate = salesPersonCustomerContact.interactionDate;
```

##
```SQL
SELECT salesPersonCustomerContact.salesPerson, COUNT(*) AS contacts, COUNT(sale.id) AS sales FROM
  salesPersonCustomerContact
LEFT JOIN
  sale
ON salesPersonCustomerContact.customer = sale.customer AND salesPersonCustomerContact.interactionDate = sale.saleDate
GROUP BY salesPersonCustomerContact.salesPerson;
```

##
```SQL
SELECT salesPersonCustomerContact.salesPerson, COUNT(*) AS contacts, COUNT(sale.id) AS sales, COUNT(sale.id) / COUNT(*) AS closingRation, SUM(sale.price) AS revenue FROM
  salesPersonCustomerContact
LEFT JOIN
  sale
ON salesPersonCustomerContact.customer = sale.customer AND salesPersonCustomerContact.interactionDate = sale.saleDate
GROUP BY salesPersonCustomerContact.salesPerson
ORDER BY revenue DESC;
```

##
Now the data has been changed to information, make a decision - who do you fire?
```SQL
SELECT salesPersonCustomerContact.salesPerson, salesPerson.name, salesPerson.surName, COUNT(*) AS contacts, COUNT(sale.id) AS sales, COUNT(sale.id) / COUNT(*) AS closingRation, SUM(sale.price) AS revenue, SUM(sale.price * salesPerson.comission) AS comission FROM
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

##
```SQL
ALTER TABLE cars ADD COLUMN rrp DECIMAL(8,2);
```

##
```SQL
SELECT * FROM cars;
```

##
```SQL
UPDATE cars 
SET rrp = 10000;
```

##
```SQL
SELECT car, AVG(price) FROM sale GROUP BY car;
```

##
```SQL
UPDATE cars A, (SELECT car, AVG(price) * 1.1 AS avgPrice FROM sale GROUP BY car) B
SET A.rrp = B.avgPrice
WHERE A.id = B.car AND B.avgPrice > 10000;
```

##
```SQL
SELECT * FROM cars;
```