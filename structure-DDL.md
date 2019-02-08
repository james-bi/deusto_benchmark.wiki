# Create Database Entities and Relationships

## Create Empty Database
```sql
DROP DATABASE deusto_cars;
CREATE DATABASE deusto_cars;
````

## Switch to Use `deusto_cars`
```sql
USE deusto_cars;
```

## Create `cars` Table
Note use of automatic primary key
```sql
DROP TABLE IF EXISTS cars;

CREATE TABLE cars(id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT, description CHAR(32), mpg DECIMAL(3, 1), cyl TINYINT UNSIGNED, disp DECIMAL(4, 1), hp SMALLINT, drat DECIMAL(3, 2), wt DECIMAL(4, 3), qsec DECIMAL(4, 2), vs BIT, am BIT, gear TINYINT UNSIGNED, carb TINYINT UNSIGNED);
```

## Create `customer` Table
```sql
DROP TABLE IF EXISTS customer;

CREATE TABLE customer(id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT, name VARCHAR(32), surname VARCHAR(32), email VARCHAR(32), phone INT UNSIGNED);
```

## Create `salesPerson` Table
Note `DECIMAL` precision
```sql
DROP TABLE IF EXISTS salesPerson;

CREATE TABLE salesPerson(id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY, name CHAR(32), surname CHAR(32), comission DECIMAL(3,2));
```

## Create Table `servicePack`
Note `ENUM` field
```sql
DROP TABLE IF EXISTS servicePack;

CREATE TABLE servicePack(servicePack ENUM('ninguno', 'basico', 'completo') PRIMARY KEY, servicePackCost DECIMAL(5,2));
```

## Create `sale` Table
Note key dependencies
```sql
DROP TABLE IF EXISTS sale;

CREATE TABLE sale(id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY, car INT UNSIGNED, customer INT UNSIGNED, salesPerson INT UNSIGNED, saleDate DATE, price DECIMAL(8,2), currency CHAR(3), servicePack ENUM('ninguno', 'basico', 'completo'), FOREIGN KEY (car) REFERENCES cars(id), FOREIGN KEY (customer) REFERENCES customer(id), FOREIGN KEY (salesPerson) REFERENCES salesPerson(id), FOREIGN KEY (servicePack) REFERENCES servicePack(servicePack));
```

## Create Table `salesPersonCustomerContact`
Note many to many relationships with `salesPerson` and `customer`  
Note concatenated `PRIMARY KEY`
```sql
DROP TABLE IF EXISTS salesPersonCustomerContact;

CREATE TABLE salesPersonCustomerContact(salesPerson INT UNSIGNED, customer INT UNSIGNED, interactionDate DATE, interactionDesc TEXT, PRIMARY KEY(salesPerson, customer, interactionDate), FOREIGN KEY (customer) REFERENCES customer(id), FOREIGN KEY (salesPerson) REFERENCES salesPerson(id));
```