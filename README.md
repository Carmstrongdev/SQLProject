# 🔐 Apply Filters to SQL Queries

## 📌 Project Overview

In this project, I used **SQL** to investigate security-related activity and identify employees and login attempts that needed attention.

The main goal was to use **SQL filters** to narrow down large amounts of data and quickly find the information relevant to each security task.

I worked with two tables:

* `log_in_attempts` — Used to investigate login activity
* `employees` — Used to identify employee computers that needed security updates

Throughout the project, I used SQL operators such as **`AND`**, **`OR`**, **`NOT`**, and **`LIKE`** to filter the data.

---

## 🎯 Objectives

* Investigate failed login attempts after business hours
* Investigate login attempts on specific dates
* Identify login attempts originating outside of Mexico
* Identify Marketing employees in the East building
* Identify employees in the Finance and Sales departments
* Identify employees who are not part of the IT department

---

# 1️⃣ Retrieve Failed Login Attempts After Business Hours

A potential security incident occurred after business hours. Since business hours end at **18:00**, I needed to find all failed login attempts that occurred after that time.

### 💻 SQL Query

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00'
  AND success = FALSE;
```

### 🔎 What I Did

I started by selecting all data from the `log_in_attempts` table.

I then used a `WHERE` clause with the **`AND` operator** to filter the results.

The query checks two conditions:

* `login_time > '18:00'` — Finds login attempts after 18:00.
* `success = FALSE` — Finds login attempts that failed.

Using `AND` means **both conditions must be true** for a record to be returned.

This allowed me to focus specifically on **failed login attempts that occurred after business hours**.

### 📸 Screenshot

<p align="center">
  <img src="https://i.imgur.com/41Lz9TM.png" alt="SQL query and output" width="800">
</p>

# 2️⃣ Retrieve Login Attempts on Specific Dates

A suspicious event occurred on **2022-05-09**. I needed to investigate login activity from **2022-05-09** and the previous day, **2022-05-08**.

### 💻 SQL Query

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
   OR login_date = '2022-05-08';
```

### 🔎 What I Did

I selected all data from the `log_in_attempts` table and used a `WHERE` clause with the **`OR` operator**.

The query checks two dates:

* `login_date = '2022-05-09'` — Finds login attempts from May 9.
* `login_date = '2022-05-08'` — Finds login attempts from May 8.

I used `OR` because I wanted login attempts from **either date**.

This allowed me to review login activity from the day of the suspicious event and the day before it.

### 📸 Screenshot

<p align="center">
  <img src="https://i.imgur.com/fad3ASE.png" alt="Login attempts on specific dates" width="800">
</p>
---

# 3️⃣ Retrieve Login Attempts Outside of Mexico

After reviewing the login data, I needed to investigate login attempts that originated **outside of Mexico**.

### 💻 SQL Query

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

### 🔎 What I Did

I selected all data from the `log_in_attempts` table and used the **`NOT` operator** to exclude login attempts from Mexico.

I used `LIKE` with the pattern `MEX%` because the dataset represents Mexico using values such as:

* `MEX`
* `MEXICO`

The `%` symbol is a **wildcard** that represents any number of characters.

For example:

```text
MEX
MEXICO
MEXICAN
```

would all match:

```sql
'MEX%'
```

Using `NOT` reverses the filter, so the query returns login attempts where the country **does not** match the Mexico pattern.

### 📸 Screenshot

<p align="center">
  <img src="https://i.imgur.com/geNDdzu.png" alt="Login attempts outside of Mexico" width="800">
</p>

# 4️⃣ Retrieve Employees in Marketing

My team needed to update computers belonging to employees in the **Marketing department** who work in the **East building**.

I needed to identify these employees and their machine information before the security updates could be performed.

### 💻 SQL Query

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

### 🔎 What I Did

I selected all data from the `employees` table and used a `WHERE` clause with the **`AND` operator**.

The query checks two conditions:

* `department = 'Marketing'` — Finds employees in the Marketing department.
* `office LIKE 'East%'` — Finds employees who work in the East building.

I used `LIKE 'East%'` because the `office` column contains the building name followed by a specific office number.

For example, this pattern can match:

```text
East-101
East-202
East-305
```

Using `AND` ensures that the results only include employees who meet **both requirements**.

### 📸 Screenshot

<p align="center">
  <img src="https://i.imgur.com/r6l3Dyd.png" alt="Marketing employees in the East building" width="800">
</p>
