# Experiment 7: PL/SQL – Variables, Control Structures and Loops

## AIM
To write and execute simple PL/SQL programs using variables, loops, and conditional statements.


## THEORY

PL/SQL, which stands for Procedural Language extensions to the Structured Query Language (SQL). It is a combination of SQL along with the procedural features of programming languages.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:
- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

# PL/SQL Programs – Steps and Expected Output

## 1. Write a PL/SQL program to find the Greatest of Two Numbers

### Steps:
- Declare two numeric variables and initialize them.
- Use an `IF` statement to compare the values.
- Display the greater number using `DBMS_OUTPUT.PUT_LINE`.

**Program**

```
SELECT
    CASE
        WHEN 10 > 20 THEN '10 is Greatest'
        WHEN 20 > 10 THEN '20 is Greatest'
        ELSE 'Both are Equal'
    END AS Result;
```


**Expected Output:**  

![alt text](image.png)

---

## 2. Write a PL/SQL program to Calculate Sum of First N Natural Numbers

### Steps:
- Declare a variable `n` and assign a value (e.g., 10).
- Initialize a `sum` variable to 0.
- Use a `WHILE` loop to iterate from 1 to `n`, adding each number to the sum.
- Display the result using `DBMS_OUTPUT.PUT_LINE`.

**Program**

```
WITH RECURSIVE Numbers(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1
    FROM Numbers
    WHERE n < 10
)
SELECT SUM(n) AS Total_Sum
FROM Numbers;
```

**Expected Output:**  

![alt text](image-1.png)

---

## 3. Write a PL/SQL program to generate Fibonacci series

### Steps:
- Declare the variable `n` to indicate how many terms to generate.
- Initialize the first two Fibonacci numbers (0 and 1).
- Use a loop to generate the next terms using the formula `c = a + b`.
- Print each term in the series.

**Program**

```
WITH RECURSIVE Fibonacci(a, b, n) AS (
    SELECT 0, 1, 1
    UNION ALL
    SELECT b, a + b, n + 1
    FROM Fibonacci
    WHERE n < 10
)
SELECT a AS Fibonacci_Series
FROM Fibonacci;
```

**Expected Output:**  

![alt text](image-2.png)

---

## 4. Write a PL/SQL Program to display the number in Reverse Order

### Steps:
- Declare a variable `n` and assign a value (e.g., 1535).
- Use a loop to extract each digit using modulo and reverse the number.
- Display the reversed number.

**Program**

```
WITH RECURSIVE ReverseNum(num, rev) AS (
    SELECT 12345, 0
    UNION ALL
    SELECT num / 10, rev * 10 + num % 10
    FROM ReverseNum
    WHERE num > 0
)
SELECT rev AS Reverse_Number
FROM ReverseNum
WHERE num = 0;
```

**Expected Output:**  

![alt text](image-3.png)

---

## 5. Write a PL/SQL program to find the largest of three numbers

### Steps:
- Declare three numeric variables `a`, `b`, and `c`.
- Use nested `IF-ELSIF-ELSE` conditions to find the largest among the three.
- Display the largest number.

**Program**

```
SELECT
    CASE
        WHEN 10 >= 20 AND 10 >= 30 THEN '10 is Largest'
        WHEN 20 >= 10 AND 20 >= 30 THEN '20 is Largest'
        ELSE '30 is Largest'
    END AS Result;
```

**Expected Output:**  

![alt text](image-4.png)

## RESULT
Thus, the PL/SQL programs using variables, conditionals, and loops were executed successfully.
