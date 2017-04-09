## 182. Duplicate Emails : 
https://discuss.leetcode.com/topic/7485/i-have-this-simple-approach-anybody-has-some-other-way

limit offset

## 183: 
Three ways, 1 where (2 inner join) and 3 NOT IN

## 197: 
https://discuss.leetcode.com/topic/21614/my-simple-solution-using-inner-join

can also use: `SELECT DATE('2015-02-01')-1, SUBDATE(DATE('2015-02-01'),1)`

## 196:
尝试了很多方法 
#### Method 1: 我的最初想法是用not in () AND not in ()

```
delete
from Person
where Id not in (
    select min(b.Id)
    from Person b
    group by b.Email
    having count(*) > 1
)
AND Id not in (
    select c.Id
    from Person c
    group by c.Email
    having count(*) = 1
)
```
但是有问题, 有人说最好用join
> http://stackoverflow.com/questions/18845227/select-where-in-and-not-in

#### Method 2: 用limit只return group 后的第一个值

My post of the problem: https://discuss.leetcode.com/topic/85732/my-solution-using-limit-offset-but-has-a-problem

#### Method 3: From discussion
其实可以用min(Id)
```
delete
from Person
where Id not in (
    select b.Id
    from (
        select min(Id) as Id
        from Person
        group by Email
    ) b
)
```
 > Further question: NOT IN vs. NOT EXIST

#### Method 4: simplest 
> https://discuss.leetcode.com/topic/15672/solution-in-a-single-query-without-any-conflicts/2



## 176

#### Method 1: find the Max(Salary) in the group where highest salary not exist

#### Method 2: Using group by and limit

Failed Cases: Null   and   solution: > https://discuss.leetcode.com/topic/76970/query-doesn-t-work/2
