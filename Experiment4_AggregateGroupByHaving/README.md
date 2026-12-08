# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**

```
What is the total number of appointments scheduled for each day?

Table: Appointments

name                 type
-------------------  ----------
AppointmentID        INTEGER
PatientID            INTEGER
DoctorID             INTEGER
AppointmentDateTime  DATETIME
Purpose              TEXT
Status               TEXT
```

```
SELECT
    DATE(AppointmentDateTime) AS AppointmentDate,
    COUNT(*) AS TotalAppointments
FROM
    Appointments
GROUP BY
    AppointmentDate
ORDER BY
    Appointmentdate ASC;
```

**Output:**

![alt text](image.png)

**Question 2**

```
How many male and female doctors are there in each medical specialty?

Sample table:Doctors Table



For example:

Result
Specialty          Gender    TotalDoctors
-----------------  --------  --------------
Cardiology         Male      1
Dermatology        Male      1
Gastroenterology   Female    4
Gastroenterology   Male      1
Pediatrics         Female    1
Pediatrics         Male      2
```

```
SELECT
    Specialty,
    Gender,
    COUNT(*) AS TotalDoctors
FROM
    Doctors
GROUP BY
    Specialty,
    Gender
ORDER BY
    Specialty,
    Gender;
```

**Output:**

![alt text](image-1.png)

**Question 3**

```
What is the count of male and female patients?
Sample table: Patients Table


For example:

Result
Gender      TotalPatients
----------  -------------
Female      5
Male        5
```

```
SELECT Gender, COUNT(*) AS TotalPatients FROM Patients GROUP BY Gender;
```

**Output:**

![alt text](image-2.png)

**Question 4**

```
Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 

-------------+----------------+------------+-------+-------------

        3002 | Nick Rimando   | New York   |   100 |        5001

        3007 | Brad Davis     | New York   |   200 |        5001

        3005 | Graham Zusi    | California |   200 |        5002

```

```
SELECT COUNT(grade) AS "COUNT"
FROM customer;
```

**Output:**

![alt text](image-3.png)

**Question 5**

```
Write a SQL query to find the number of employees who are having the same age removing the duplicate values.
Sample table: employee

```

```
SELECT COUNT(DISTINCT age) AS COUNT
FROM employee;
```

**Output:**

![alt text](image-4.png)

**Question 6**

```
Write a SQL query to return the total number of rows in the 'customer' table where the city is Noida.

Sample table: customer
For example:

Result
COUNT
----------
1

```

```
SELECT COUNT(*) AS COUNT FROM customer WHERE city = 'Noida';
```

**Output:**

![alt text](image-5.png)

**Question 7**

```
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

Sample table: customer

For example:

Result
COUNT
----------
9

```

```
SELECT COUNT(*)
AS COUNT FROM customer
WHERE city != 'Noida';
```

**Output:**

![alt text](image-6.png)

**Question 8**

```
Write the SQL query that achieves the grouping of data by occupation, calculates the total work hours for each occupation, and excludes occupations where the total work hour sum is not greater than 20.
Sample table: employee1

For example:

Result
occupation  SUM(workhour)
----------  -------------
Business    30
Doctor      30
Engineer    24
Teacher     27
```

```
SELECT occupation,SUM(workhour) AS "SUM(workhour)"
FROM employee1
GROUP BY occupation
HAVING SUM(workhour)>20;
```

**Output:**

![alt text](image-7.png)

**Question 9**

```
Which cities (addresses) in the "customer1" table have an average salary lesser than Rs. 15000
Sample table: customer1

For example:

Result
address     AVG(salary)
----------  -----------
Ahmedabad   2000.0
Bhopal      8500.0
Delhi       1500.0
Hyderabad   4500.0
Indore      10000.0
Kota        2000.0
Mumbai      6500.0
```

```
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)<15000;
```

**Output:**

![alt text](image-8.png)

**Question 10**

```
Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 400,000.
Sample table: employee

For example:

Result
age         MIN(income)
----------  -----------
32          200000
40          350000
```

```
SELECT age, MIN(income)
FROM employee
GROUP BY age
HAVING MIN(income)<400000;
```

**Output:**

![alt text](image-9.png)

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
