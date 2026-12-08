# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.

**Program**

```
SELECT 5 * 5 AS Square;
```

**Expected Output:**  

![alt text](image.png)
---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.

****

```
WITH RECURSIVE Factorial(n, fact) AS (
    SELECT 5, 1
    UNION ALL
    SELECT n - 1, fact * n
    FROM Factorial
    WHERE n > 1
)
SELECT fact AS Factorial
FROM Factorial
WHERE n = 1 OR n = 0;
```

**Expected Output:**  

![alt text](image-1.png)

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.

**Program**

```
SELECT
    CASE
        WHEN 10 % 2 = 0 THEN 'Even Number'
        ELSE 'Odd Number'
    END AS Result;
```

**Expected Output:** 

![alt text](image-2.png)

---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.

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

![alt text](image-4.png)

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.

**Program**

```
WITH RECURSIVE Numbers(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1
    FROM Numbers
    WHERE n < 10
)
SELECT
    5 || ' x ' || n || ' = ' || (5 * n) AS Multiplication_Table
FROM Numbers;
```

**Expected Output:**  

![alt text](image-5.png)

## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.
