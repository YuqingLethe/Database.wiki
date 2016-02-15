###Lab 1：The Select Clause
######Part 1: Starting the MS SQL Server Studio Manager
1. Select the Pubs database from the drop box or type the use command use Pubs to specify which database you will use
2. Write your SQL statement - highlight it – and click on Execute to run it.
3. Continue with the next question without deleting the previous one. You should be able to show me all your 10 statements at the same time.

######Part 2.  The Select Statement
1.Select fields from the authors.  How many authors are there? _______
2.Select all fields from the authors table using a wild card
3.Select all of the publishers.  How many are there? _______
4.Select all of the books.  How many are there? _______
5.Display the dates that employees were hired.
6.Display the names of publishers and their zips.
7.Create a query that will produce the following output:
```
---------------------------------------------------------------------------------------------- 
Johnson White lives in Menlo Park,CA                                                           
Marjorie Green lives in Oakland,CA                                                             
Cheryl Carson lives in Berkeley,CA                                                             
Michael O'Leary lives in San Jose,CA                                                           
Dean Straight lives in Oakland,CA                                                              
Meander Smith lives in Lawrence,KS                                                             
Abraham Bennet lives in Berkeley,CA                
```                                          
8.Create a query that will produce the following output:
```
Name                                                          
------------------------------------------------------------- 
Johnson White                                                 
Marjorie Green                                                
Cheryl Carson                                                 
Michael O'Leary                      
```                         
9.Create a query similar to 8 but display the last name followed by a comma and the first name.

10.What are the different jobs performed by employees?

```
--1
select * from dbo_authors;
select count (distinct au_id) from dbo_authors;
--2
select * from dbo_authors where au_fname like '%o%';
--3
select distinct * from dbo_publishers;
select count (distinct pub_id) from dbo_publishers;
--4
select title from dbo_titles;
select count (distinct title_id) from dbo_titles;
--5
select distinct hire_date from dbo_employee;
--6
select distinct pub_name, state from dbo_publishers;
--7
select au_fname + ' ' + au_lname + ' ' + ' lives in ' + city + ', ' + state from dbo_authors;
--8
select au_fname + ' ' + au_lname as Name from dbo_authors;
--9 
select au_lname + ', ' + au_fname as Name from dbo_authors;
--10
select distinct job_desc from dbo_jobs;


```


***

###Lab 2: The Where Clause
1.	Retrieve the names of all of the authors who live in California
2.	Retrieve the names of all of the authors who live in either California or Michigan
3.	Retrieve the names of all of the authors with a first name of Dean that live in California and all authors who live in Kansas
4.	Give two methods for retrieving all of the authors with a last name between L and S, but not including those beginning with S.
5.	Retrieve the names of all California authors with a contract value of 0.
6.	Display the names of all employees who have a double ‘s’, a double ‘l’, a double ‘n’ or a double ‘m’ within their last names.
7.	Retrieve all employees with a dash ‘-‘ in their id.
8.	Retrieve the titles and prices of books in the range of 20 and 30 dollars.
9.	Provide a list of all the cooking books.
10.	Provide a list of all the books costing more than $10 and published by Binnet & Hardley 
11.	Retrieve all the foreign publishers.
12.	Provide a list of the stores located in Washington.

```
--1
SELECT distinct au_fname, au_lname from dbo_authors where state = 'CA';
--2
select distinct au_fname, au_lname from dbo_authors where state = 'CA' or state = 'MI';
--3
select distinct au_fname, au_lname from dbo_authors where (au_fname like '%Dean%' and state = 'CA') or (state = 'KS');
--4
select distinct au_fname, au_lname from dbo_authors where au_lname like '[L-R]%';
select distinct au_fname, au_lname from dbo_authors where au_lname like '[L-S]%' and au_lname like '[^S]%';
select distinct au_fname, au_lname from dbo_authors where au_lname like '[L-S]%' and au_lname not like 'S%';
select distinct au_fname, au_lname from dbo_authors where au_lname like '[L-S]%'
and au_lname not in (select au_lname from dbo_authors where au_lname like 'S%');
--5
select distinct au_fname, au_lname from dbo_authors where contract = 0;
--6
select distinct fname, lname from dbo_employee where lname like '%ss%' or lname like '%ll%'
or lname like '%nn%'or lname like '%mm%';
select distinct fname, lname from dbo_employee where lname like '%s%s%' or lname like '%l%l%'
or lname like '%n%n%'or lname like '%m%m%';
--7
select distinct * from dbo_employee where emp_id like '%-%';
--8
select distinct title, price from dbo_titles where price >= 20 and price <= 30;
--9
select distinct * from dbo_titles where type like '%cook%';
--10
select distinct title, price, dbo_titles.pub_id, pub_name from dbo_titles, dbo_publishers 
where dbo_titles.pub_id = dbo_publishers.pub_id and price > 10 and pub_name = 'Binnet & Hardley';
--11
select distinct * from dbo_publishers where country <> 'USA';
select distinct * from dbo_publishers where state is null;
--12
select distinct * from dbo_stores where state = 'WA';

```


***
### Lab 3: