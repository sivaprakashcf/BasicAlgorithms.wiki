
1. Find Nth Highest Salary - say 2nd Highest Salary

   Select a Salary from a Row - if there is only one salary in other rows which is greater than the current row salary
  
   select Salary from Employee e where 1 =  ( select count(Salary) from Employee 
   where Salary > e.Salary)


2. NVL in Oracle, ISNULL in MySQL - if no such 2nd salary is not there - say all salary values are same 10000

   select IFNULL(Salary, NULL) as SecondHighestSalary  from Employee e where 1 =  ( select count(Salary) from Employee 
   where Salary > e.Salary)

3. use exists , not exists - is also a better to do this 

4. ORDER BY DESC - AND LIMIT 1 OFFSET 1 
   ie you order by desc and get only top 

  SELECT
    IFNULL(
      (SELECT DISTINCT Salary
       FROM Employee
       ORDER BY Salary DESC
        LIMIT 1 OFFSET 1),
    NULL) AS SecondHighestSalary

5. Oracle - RANK()

SELECT Salary As SecondHighestSalary
FROM (
SELECT Salary, RANK() OVER (ORDER BY Salary DESC) As rnk
FROM Employee
) t
WHERE rnk = 2
UNION
SELECT null
LIMIT 1

Unlike the RANK and DENSE_RANK functions, the ROW_NUMBER function simply returns the row number of the sorted records starting with 1. For example, if RANK and DENSE_RANK functions of the first two records in the ORDER BY column are equal, both of them are assigned 1 as their RANK and DENSE_RANK. However, the ROW_NUMBER function will assign values 1 and 2 to those rows without taking the fact that they are equally into account. Execute the following script to see the ROW_NUMBER function in action.

RANK: This gives you the ranking within your ordered partition. Ties are assigned the same rank, with the next ranking(s) skipped. Therefore, if you have 3 items at rank 2, the next rank listed will be ranked 5.

DENSE_RANK: This gives you the ranking within your ordered partition, but the ranks are consecutive in it. Also, no ranks are skipped if there are ranks with multiple items.

