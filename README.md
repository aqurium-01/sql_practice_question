# sql_practice_question

sql question are form https://www.sql-practice.com/ 


1. Show first name, last name, and gender of patients whose gender is 'M'
```sql
   select 
first_name,
last_name,
gender
from patients
where gender = 'M';
```
2.Show first name and last name of patients who does not have allergies. (null)
```sql
SELECT
first_name,
last_name
FROM PATIENTS
WHERE ALLERGIES IS NULL;
```
3. Show first name of patients that start with the letter 'C'
```sql   
SELECT 
first_name
FROM PATIENTS
WHERE first_name LIKE C%
```
4.Show first name and last name of patients that weight within the range of 100 to 120 (inclusive)
```sql
SELECT 
first_name,
last_name
FROM PATIENTS
WHERE WEIGHT between 100 AND 120
```
5.Update the patients table for the allergies column. If the patient's allergies is null then replace it with 'NKA'
```sql
UPDATE PATIENTS
SET allergies = 'NKA'
WHERE allergies IS NULL
```
6.Show first name and last name concatinated into one column to show their full name.
```sql
SELECT
  CONCAT(first_name, ' ', last_name) AS full_name
FROM patients;
```
7.Show first name, last name, and the full province name of each patient.

Example: 'Ontario' instead of 'ON'
```sql
SELECT
first_name,
last_name,
province_id
FROM PATIENTS
```
8.Show how many patients have a birth_date with 2010 as the birth year.
``` sql
select
count(*)
birth_date
from patients
where year(birth_date) = 2010
```

