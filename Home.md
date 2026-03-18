

# 1. Count the total number of employees.

सभी employees की कुल संख्या निकालने की query

SELECT COUNT(*) AS total_employees FROM employees;

SQL में employees की कुल संख्या (total employees) निकालने के लिए COUNT() function का उपयोग किया जाता है।

COUNT(*) → सभी rows (employees) को count करता है

employees → table का नाम

total_employees → result का column नाम

👉 यह query employees table में कुल कितने employees हैं बताती है।
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c16b90bc-3014-4955-9fa8-705738b5928f" />

# 2. Get the average salary of all employees.

SQL Query

SELECT AVG(salary) AS average_salary FROM employees;

SQL में सभी employees की average salary निकालने के लिए AVG() function का उपयोग किया जाता है।

AVG() → किसी column का average (औसत) निकालता है

salary → salary वाला column

employees → table का नाम

average_salary → result column का नाम only for Display not a Table & structure 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0e52fdf7-502a-4406-a3e1-f3c1c0ea8dc3" />

# 3. Find the maximum salary in the company.

Basic SQL Query

SELECT MAX(salary) FROM employees;

SQL में किसी कंपनी (टेबल) में सबसे ज्यादा सैलरी (Maximum Salary) निकालने के लिए MAX() नाम का aggregate function इस्तेमाल किया जाता है।

SELECT → किस डेटा को निकालना है

MAX(salary) → salary कॉलम की सबसे बड़ी वैल्यू (maximum salary) निकालता है

FROM employees → employees टेबल से डेटा लिया जाएगा
<img width="866" height="238" alt="image" src="https://github.com/user-attachments/assets/0cf2a058-e121-4a03-ac4a-9d402c3a5634" />

# 4. Get the minimum salary in department 80.

SELECT → कौन सा डेटा निकालना है

MIN(salary) → salary कॉलम की सबसे कम वैल्यू निकालता है

FROM employees → employees टेबल से डेटा लिया जाएगा

SQL Query

SELECT MIN(salary) FROM employees WHERE department_id = 80;

<img width="894" height="122" alt="image" src="https://github.com/user-attachments/assets/20638e63-8319-4424-848d-7bf3fdbd82b5" />

# 5. Get total salary paid by each departments.
SQL Query:

SELECT department_id, SUM(salary) AS total_salary FROM employees GROUP BY department_id;

SELECT department_id
→ यह हर department का ID दिखाता है।

SUM(salary)
→ यह उस department के सभी employees की salary को जोड़ता है (total salary)।

AS total_salary
→ यह result column का नाम “total_salary” रखता है।

FROM employees
→ यह बताता है कि data employees table से लिया जा रहा है।

GROUP BY department_id
→ यह employees को department के हिसाब से group करता है, ताकि हर department का अलग-अलग total निकल सके।

<img width="1234" height="558" alt="image" src="https://github.com/user-attachments/assets/eb1957f1-dc43-4b63-b024-9adff858423d" />

# 6. Find number of employees per job title.

job title के अनुसार कितने employees हैं, यह निकालना है। इसके लिए SQL में COUNT() और GROUP BY का इस्तेमाल करेंगे।

SQL Query:

SELECT job_id, COUNT(*) AS total_employees FROM employees GROUP BY job_id;

SELECT job_id
→ यह हर employee का job title (जैसे Manager, Clerk आदि) दिखाता है।

COUNT(*)
→ यह हर job title के अंदर employees की संख्या गिनता है।

AS total_employees
→ output column का नाम “total_employees” रखता है।

FROM employees
→ data employees table से लिया जा रहा है।

GROUP BY job_id
→ यह employees को job title के हिसाब से group करता है।

<img width="1033" height="688" alt="image" src="https://github.com/user-attachments/assets/4e8c8392-6df8-40fb-b44a-1fb615036676" />

# 7. Get average salary per department.

Basic SQL Query:

SELECT department, AVG(salary) AS avg_salary FROM employees GROUP BY department;

SQL में “average salary per department” निकालने के लिए हम GROUP BY और AVG() function का उपयोग करते हैं।
SELECT department, AVG(salary)

यहाँ हम department का नाम और salary का average (औसत) निकाल रहे हैं।

AVG(salary) एक aggregate function है जो सभी salaries का average देता है।

🔹 2. FROM employees

यह बताता है कि data employees table से लिया जा रहा है।

🔹 3. GROUP BY department

यह सबसे important part है।

यह सभी rows को department के हिसाब से group करता है।

फिर हर group के लिए अलग-अलग average calculate होता है।








