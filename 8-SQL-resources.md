# GROUP BY
比较详尽的group by用法说明，keywords: CUBE ROLLUP
> http://www.chhua.com/web-note617

一个易错之处,在本科lab3 Q8
```
8.	How many titles do we have for each author?  Display author name and totals.
Column 'dbo_authors.au_fname' is invalid in the select list because it is not contained in either an aggregate function or the GROUP BY clause.

The right answer is:
select au_lname, count(title)
	from dbo_titleauthor, dbo_titles, dbo_authors
	where dbo_authors.au_id = dbo_titleauthor.au_id and dbo_titleauthor.title_id = dbo_titles.title_id 
	group by au_lname;

Must use the same field in group by and select column.
```
