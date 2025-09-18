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

9. Show all the columns from admissions where the patient was admitted and discharged on the same day.
```SQL
   SELECT *
FROM admissions
WHERE admission_date = discharge_date;
```
10 Based on the cities that our patients live in, show unique cities that are in province_id 'NS'.
```SQL
SELECT DISTINCT(city) AS unique_cities
FROM patients
WHERE province_id = 'NS';
```

11. Show unique birth years from patients and order them by ascending.
```SQL
    SELECT
  DISTINCT YEAR(birth_date) AS birth_year
FROM patients
ORDER BY birth_year;
```

12. Show unique first names from the patients table which only occurs once in the list.

For example, if two or more people are named 'John' in the first_name column then don't include their name in the output list. If only 1 person is named 'Leo' then include them in the output.
```SQL
SELECT first_name
FROM patients
GROUP BY first_name
HAVING COUNT(first_name) = 1
```

13. Show patient_id and first_name from patients where their first_name start and ends with 's' and is at least 6 characters long.
```SQL
    SELECT
FIRST_NAME,
patient_id
from patients
where first_name like 's____%S'
```

14. Display every patient's first_name.
Order the list by the length of each name and then by alphabetically.
```SQL
SELECT
  FIRST_NAME,
  LEN(first_name)
FROM patients
ORDER BY LEN(first_name) ASC, first_name ASC;
```

15 Show the total amount of male patients and the total amount of female patients in the patients table.
Display the two results in the same row.
```SQL
select
gender,
CASE 
WHEN gender = 'M' THEN 'MALE'
WHEN gender = 'F' THEN 'FEMALE'
END
from patients
```

16.Show first and last name, allergies from patients which have allergies to either 'Penicillin' or 'Morphine'. Show results ordered ascending by allergies then by first_name then by last_name.
```SQL
SELECT
first_name,
last_name,
allergies
FROM patients
WHERE allergies ='Penicillin' or  allergies='Morphine'
ORDER BY ALLERGIES ASC,first_name ASC , last_name ASC
```

17. Show the city and the total number of patients in the city.
Order from most to least patients and then by city name ascending.
```SQL
SELECT
CITY,
count (*) AS NUM_PATIENT 
FROM patients
group by CITY 
order by NUM_PATIENT desc, CITY ASC
```

18. Show patient_id, attending_doctor_id, and diagnosis for admissions that match one of the two criteria:
1. patient_id is an odd number and attending_doctor_id is either 1, 5, or 19.
2. attending_doctor_id contains a 2 and the length of patient_id is 3 characters.
```SQL
SELECT
patient_id,
diagnosis,
attending_doctor_id
FROM admissions
WHERE 
(patient_id %2!=0 AND attending_doctor_id IN (1,5,19)
 OR
 attending_doctor_id LIKE '%2%' AND LEN(patient_id)=3)
```

19.display the first name, last name and number of duplicate patients based on their first name and last name.

Ex: A patient with an identical name can be considered a duplicate.
```SQL
select

 first_name,
 last_name,
 count (*) as number_of_duplicates
from patients
group by first_name , last_name
having count(first_name) =  2
```

20. 
For each doctor, display their id, full name, and the first and last admission date they attended.
```SQL
select
d.doctor_id ,
concat(d.first_name,' ',d.last_name),
max(a.admission_date) as lastdate,
min(a.admission_date) as firstdate
from doctors as d
join admissions as a
on d.doctor_id = a.attending_doctor_id
group by a.attending_doctor_id
```

21. Display patient's full name,
height in the units feet rounded to 1 decimal,
weight in the unit pounds rounded to 0 decimals,
birth_date,
gender non abbreviated.

Convert CM to feet by dividing by 30.48.
Convert KG to pounds by multiplying by 2.205.
```SQL
select
concat(first_name,' ',last_name),
round(height/30.48,1) as feet,
round (weight*2.205,0) as pounds,
birth_date,
case 
when gender = 'M' THEN 'MALE' 
WHEN gender = 'F' THEN 'FEMALE'
END AS GENDER_NAME
FROM patients
```

22.Show patient_id, first_name, last_name from patients whose does not have any records in the admissions table. (Their patient_id does not exist in any admissions.patient_id rows.)
```SQL
select 
patient_id,
first_name,
last_name
from patients
where patient_id not in (select patient_id from admissions)
```

23. Display a single row with max_visits, min_visits, average_visits where the maximum, minimum and average number of admissions per day is calculated. Average is rounded to 2 decimal places.
```SQL
select 
max (totaldates) as maxdate ,
min (totaldates) as mindates,
round(avg (totaldates),2) as avgsales
from (
  select
count(admission_date) as totaldates 
from admissions
group by admission_date
  ) as sub
```

24.Show all of the patients grouped into weight groups.
Show the total amount of patients in each weight group.
Order the list by the weight group decending.

For example, if they weight 100 to 109 they are placed in the 100 weight group, 110-119 = 110 weight group, etc.
```SQL
select
floor(weight/10)*10 as weight_group,
count (*) as patient_number
from patients
group by weight_group
order by weight_group desc
```

25.Show patient_id, weight, height, isObese from the patients table.

Display isObese as a boolean 0 or 1.

Obese is defined as weight(kg)/(height(m)2) >= 30.

weight is in units kg.

height is in units cm.
```SQL
SELECT 
  patient_id, 
  weight, 
  height, 
  (CASE 
    WHEN weight / POWER(height / 100.0, 2) >= 30 THEN 1
    ELSE 0
  END) AS isObese
FROM patients;
```

26.Show patient_id, first_name, last_name, and attending doctor's specialty.
Show only the patients who has a diagnosis as 'Epilepsy' and the doctor's first name is 'Lisa'

Check patients, admissions, and doctors tables for required information.
```SQL
select
p.patient_id,
p.first_name,
p.last_name,
d.specialty
from patients as p
join admissions as a
on p.patient_id = a.patient_id
join doctors as d 
on a.attending_doctor_id = d.doctor_id
where a.diagnosis = 'Epilepsy' and d.first_name = 'Lisa'
```

27.All patients who have gone through admissions, can see their medical documents on our site. Those patients are given a temporary password after their first admission. Show the patient_id and temp_password.

The password must be the following, in order:
1. patient_id
2. the numerical length of patient's last_name
3. year of patient's birth_date
```SQL
select
p.patient_id,
concat(p.patient_id,len(p.last_name),year(p.birth_date))
from patients as p
join admissions as a 
on p.patient_id = a.patient_id
group by p.patient_id
```

28.Each admission costs $50 for patients without insurance, and $10 for patients with insurance. All patients with an even patient_id have insurance.

Give each patient a 'Yes' if they have insurance, and a 'No' if they don't have insurance. Add up the admission_total cost for each has_insurance group.
```SQL
select
case when patient_id %2!=0 then 'yes'
else 'no'
end as insurance ,
sum(case when patient_id %2!=0 then 50
else 10
end )as total 

from admissions
group by insurance
```

29.Show the provinces that has more patients identified as 'M' than 'F'. Must only show full province_name
```SQL
select
province_names.province_name
from patients 
join province_names
on patients.province_id = province_names.province_id
group by province_names.province_name
having 
count(case when patients.gender = 'M' then 1  end)>
count(case when patients.gender = 'F' then 1  end)
```

30.We are looking for a specific patient. Pull all columns for the patient who matches the following criteria:
- First_name contains an 'r' after the first two letters.
- Identifies their gender as 'F'
- Born in February, May, or December
- Their weight would be between 60kg and 80kg
- Their patient_id is an odd number
- They are from the city 'Kingston'
 ```SQL
  
SELECT
first_name,
gender,
birth_date,
weight,
patient_id,
city,
last_name,
allergies,
height,
province_id
FROM patients
WHERE first_name LIKE '__r%'
and gender = 'F'
and month(birth_date) in (2,5,12)
and weight  between '60' and '80'
and patient_id %2!=0
and city = 'Kingston'
```

31.Show the percent of patients that have 'M' as their gender. Round the answer to the nearest hundreth number and in percent form.
```SQL
select
concat(
round(1.0*(count(case when gender = 'M' then 1 end))/count(gender)*100,2), '%')
from patients
```

32.For each day display the total amount of admissions on that day. Display the amount changed from the previous date.
```SQL
select
admission_date,
count(admission_date) as totalnum,
count(admission_date)-lag(count(admission_date)) over (order by admission_date)
from admissions
group by admission_date
```

33.Sort the province names in ascending order in such a way that the province 'Ontario' is always on top.
```SQL
select
province_name 
from province_names
order by  (case when province_name =  'Ontario' then 0 else province_name end)
```

34.We need a breakdown for the total amount of admissions each doctor has started each year. Show the doctor_id, doctor_full_name, specialty, year, total_admissions for that year.
```SQL
select
doctors.doctor_id,
concat(doctors.first_name,' ',doctors.last_name),
doctors.specialty,
year(admissions.admission_date),
count(*)

from doctors
join admissions
on admissions.attending_doctor_id = doctors.doctor_id
group by doctors.doctor_id , year(admissions.admission_date)
```







    


