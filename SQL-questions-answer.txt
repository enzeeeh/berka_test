1. Write a query in SQL to produce the output of employees name, salary, 
and job name as a format of 'Employee & Title'

SELECT
  e.first_name,
  e.last_name,
  s.salary,
  t.title,
  CONCAT(e.first_name, ' ', e.last_name, ' & ', t.title) AS "Employee & Title"
FROM
  employees e
JOIN
  salaries s ON e.emp_no = s.emp_no
JOIN
  titles t ON e.emp_no = t.emp_no

2. Write a query in SQL to display the all unique current titles in each department, 
and the median (not mean) salary for each title in each department.

SELECT
  d.dept_name,
  t.title,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY s.salary) AS median_salary
FROM
  departments d
JOIN
  dept_emp de ON d.dept_no = de.dept_no
JOIN
  employees e ON de.emp_no = e.emp_no
JOIN
  salaries s ON e.emp_no = s.emp_no
JOIN
  titles t ON e.emp_no = t.emp_no
GROUP BY
  d.dept_name,
  t.title;

3. Write a query in SQL to display all the employees name whose salary 
is greater than average salaries of all the employees

SELECT
  e.first_name,
  e.last_name
FROM
  employees e
JOIN
  salaries s ON e.emp_no = s.emp_no
WHERE
  s.salary > (SELECT AVG(salary) FROM salaries);