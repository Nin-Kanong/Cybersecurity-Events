<h1 align="center"> Let Myself In </h1>

<img width="1523" height="266" alt="image" src="https://github.com/user-attachments/assets/a5171eed-ab10-4153-a21d-d4f086eb64ef" />


---



### Lab RooM

https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp

----



## Task 1: Introduction

**Authentication Bypass** is a security vulnerability that allows someone to access a website or account without providing valid login credentials.

**Scenario:**

- The GET Bandits target the Bank of Wareville Admin Portal.
- They bypass the login page without a valid password.
- They access the admin dashboard.
- They leave files behind on the dashboard.

---


### Learning Objectives

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

----


### Question & Answer


<img width="1123" height="142" alt="image" src="https://github.com/user-attachments/assets/ffcead51-9168-478c-b26e-9d43fd7851a3" />



----




## Task 2: Breaking In


### **What Is Authentication Bypass?**

**Authentication Bypass** is a security vulnerability that allows an attacker to access a website or system without valid login credentials.

**Common Methods:**

1. **Weak Credentials:** Using default passwords like `admin:admin`.
2. **Logic Flaws:** Accessing protected pages without logging in.
3. **Session & Token Tricks:** Stealing or manipulating authentication cookies or tokens.
4. **SQL Injection (SQLi):** Manipulating database queries to bypass login authentication.


---


### What Is SQL Injection?

**SQL Injection (SQLi)** is a web security vulnerability that occurs when an application allows users to insert SQL code into input fields, changing the database query.

Example:

````sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
````


SQL Injection input:
````sql
' OR 1=1 --
````

After input:
````sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
````

**How it works:**
- ``'`` = Closes the username value.
- ``OR 1=1`` = Adds a condition that is always true.
- ``--`` = Comments out the remaining SQL query, including the password check.

> **Result:** The database may return user records without checking the correct password, allowing the attacker to bypass login.

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/5fad12a7-e5b1-4194-8725-36009e6b3f05" />



---


### **Accessing Bank of Wareville's Admin Portal**

The login page has two fields: **Username** and **Password**. It also has a **Query Preview** panel that displays the SQL query as you type.

**How it works:**

1. Enter a normal username.
2. Enter a normal password.
3. Watch the Query Preview panel.
4. Observe how your input appears inside the SQL query.
5. Pay attention to the single quotes (`'`) around your input.

---

### Picking the Lock

The goal is to bypass the admin login by changing the SQL query.

**What to look for:**

1. Enter normal text in the username and password fields.
2. Watch the **Query Preview** panel.
3. Pay attention to the single quotes (`'`) around your input.
4. Use a condition that is always true (`1=1`).
5. Use SQL comments (`--`) to ignore the remaining query.

**SQL Injection Payload:**

```
' OR 1=1 --
```

**What each part does:**

| Symbol   | Meaning                               |
| -------- | ------------------------------------- |
| `'`      | Closes the text value.                |
| `OR 1=1` | Adds an always-true condition.        |
| `--`     | Comments out the remaining SQL query. |

> The goal is to understand how SQL Injection changes the login query and bypasses authentication in this TryHackMe lab.


### You're In!

McSkidy successfully bypasses the admin login using **SQL Injection** and gains access to the admin dashboard.

**What she finds:**

1. **Flag:** Proof that the authentication bypass worked.
2. **Operation Files:** Records of the GET Bandits' activities.
3. **Target Endpoints:** A list of website pages the attackers have accessed, including Town Hall and TBFC portals.

---


### **How to Prevent SQL Injection**

**Parameterized Queries (Prepared Statements)** are a security technique that separates SQL commands from user input.

This ensures that user input is treated as **data, not executable SQL code**.

**How it works:**

- **Vulnerable Query:** User input can change the SQL command.
- **Parameterized Query:** User input cannot change the SQL command.
- **Result:** SQL Injection attacks are prevented.

**Example:**

Malicious input:

```
' OR 1=1 --
```

With parameterized queries, this is treated as ordinary text, not SQL commands.

----


### Questions & Answers

#### 1. What type of vulnerability allows an attacker to manipulate SQL queries through user input?
````
SQL Injection
````

<img width="1090" height="93" alt="image" src="https://github.com/user-attachments/assets/ac6fd71a-e11a-4257-aa80-a8106be6498c" />


----

#### 2. What is the flag displayed on the admin dashboard after successfully bypassing the login?


In this I test login with normal SQLi paylload:
````
' OR 1=1 --
````
<img width="947" height="821" alt="image" src="https://github.com/user-attachments/assets/c2c6dace-3ae6-468e-9ae5-d1ca6bcbf0a6" />


In this about username we can use anything.

<img width="965" height="947" alt="image" src="https://github.com/user-attachments/assets/b2859ea9-43a9-48de-b403-dc91d6eadd7f" />



Now after input sqli above I got successful to login to admin.


Also in this I see flag:
````
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
````

<img width="1093" height="85" alt="image" src="https://github.com/user-attachments/assets/4c6ab296-15df-4ec6-b50b-11d717beba02" />




---

#### 3. What type of SQL query defence treats user input as data rather than executable code?

````
Parameterized Queries
````

<img width="1103" height="82" alt="image" src="https://github.com/user-attachments/assets/c96db9b1-e926-4874-90dc-3074622696b0" />


---

#### 4. In SQL, what is the name for the ``--`` sequence that tells the database to ignore the rest of a line?

````
Comment
````
<img width="1097" height="106" alt="image" src="https://github.com/user-attachments/assets/d10ff698-ab65-49a9-82d8-e443694b821a" />



-----



### Now we completed the Lab:


<img width="1200" height="641" alt="image" src="https://github.com/user-attachments/assets/e96088cd-4981-4ac5-9004-6003a1284afc" />




-------
