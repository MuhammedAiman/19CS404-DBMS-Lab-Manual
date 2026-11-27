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
--
<img width="1457" height="757" alt="image" src="https://github.com/user-attachments/assets/c4e045eb-fda3-4b2a-9c38-bb1b21a90622" />


```sql
SELECT *
FROM orders
WHERE salesman_id IN
    (SELECT salesman_id 
     FROM salesman 
     WHERE city='London');
```

**Output:**

<img width="1267" height="492" alt="image" src="https://github.com/user-attachments/assets/87e4c468-1249-4b86-abad-ecff90991bc0" />


**Question 2**
---
<img width="1370" height="685" alt="image" src="https://github.com/user-attachments/assets/3153f9c8-3f34-4795-9490-a35cd36b10a1" />

```sql
SELECT commission 
FROM salesman 
WHERE salesman_id IN 
(SELECT salesman_id FROM customer WHERE city = 'Paris');
```

**Output:**

<img width="1282" height="397" alt="image" src="https://github.com/user-attachments/assets/8a787e78-3cd5-44a1-b442-3d48dd274b71" />



**Question 3**
---
<img width="1453" height="808" alt="image" src="https://github.com/user-attachments/assets/17a8228a-4742-4c34-ab0e-4cf8558a8131" />


```sql
SELECT o.ord_no, o.purch_amt, o.ord_date, o.customer_id, o.salesman_id
FROM orders o
JOIN salesman s ON o.salesman_id = s.salesman_id
WHERE s.city = 'New York';
```

**Output:**

<img width="1280" height="565" alt="image" src="https://github.com/user-attachments/assets/d4f5d0b9-f618-408f-a5a4-549b086e1962" />



**Question 4**
---
<img width="1460" height="587" alt="image" src="https://github.com/user-attachments/assets/2bca45eb-a646-4d36-a9af-ef0e4392c57f" />



```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM orders
    WHERE customer_id = 3007
);
```

**Output:**

<img width="1273" height="508" alt="image" src="https://github.com/user-attachments/assets/169a6a15-1826-4b20-b000-aee0df1cdce3" />


**Question 5**
---
<img width="1467" height="718" alt="image" src="https://github.com/user-attachments/assets/ca65d0c8-28e6-411c-8415-e473b565ab2e" />



```sql
SELECT c.customer_id, c.cust_name, c.city, c.grade, c.salesman_id
FROM customer c
WHERE c.customer_id = (
    SELECT s.salesman_id - 2001
    FROM salesman s
    WHERE s.name = 'Mc Lyon'
);
```

**Output:**

<img width="1280" height="383" alt="image" src="https://github.com/user-attachments/assets/ab74e758-471e-4583-8d3c-ac0447d4befd" />


**Question 6**
---
<img width="1396" height="518" alt="image" src="https://github.com/user-attachments/assets/914ca2d0-703f-4d0f-801e-552573dc98ee" />


```sql
SELECT * FROM CUSTOMERS WHERE ID IN (SELECT ID FROM CUSTOMERS WHERE SALARY > 1500);
```

**Output:**

<img width="1267" height="682" alt="image" src="https://github.com/user-attachments/assets/3dc9e801-dcdd-42da-b174-282f02aba7a4" />


**Question 7**
---
<img width="1377" height="797" alt="image" src="https://github.com/user-attachments/assets/b176d9f3-140e-462c-8ec4-ab1c5f1ec726" />


```sql
SELECT medication_id, medication_name, dosage
FROM Medications
WHERE dosage = (SELECT MAX(dosage) FROM Medications);
```

**Output:**

<img width="1270" height="450" alt="image" src="https://github.com/user-attachments/assets/7d5b1f87-edfc-400b-a65e-4ced0040d00b" />


**Question 8**
---
<img width="1473" height="655" alt="image" src="https://github.com/user-attachments/assets/8a47e487-739f-4db9-8f52-446d89172b55" />


```sql
SELECT student_id, student_name, subject, grade
FROM Grades
WHERE (subject, grade) IN (
    SELECT subject, MIN(grade)
    FROM Grades
    GROUP BY subject
);
```

**Output:**

<img width="1273" height="518" alt="image" src="https://github.com/user-attachments/assets/c9c77af4-c98b-46b5-b93e-293e26530d7e" />





**Question 9**
---
<img width="1380" height="650" alt="image" src="https://github.com/user-attachments/assets/4ddf1194-e5f2-420a-8e22-242d4d35cceb" />



```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**

<img width="1272" height="401" alt="image" src="https://github.com/user-attachments/assets/0e96b87f-b615-4837-b626-b36cc8d8263e" />


**Question 10**
---
<img width="1402" height="592" alt="image" src="https://github.com/user-attachments/assets/41c3b642-48e9-49f6-990c-d93469fa5b9b" />



```sql
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**

<img width="1267" height="522" alt="image" src="https://github.com/user-attachments/assets/48adccfa-d760-40e0-b132-4e4a0643e41f" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
