# Important download
* PostgreSQL Download
* Windows Graphical Installer
  * PostgreSQL Server
  * pgAdmin III - a graphical IDE
* Sample data - pagilia


# Installation and Configuration

# Creating and accessing database

## Create a database

## Create tables
```sql
CREATE TABLE Students
(StudentId INT, StudentName VARCHAR(10));
```

## Populate data in table
```sql
INSERT INTO Students (StudentId, StudentName)
SELECT 1,'John'
UNION ALL
SELECT 2,'Matt'
UNION ALL
SELECT 3,'James'
UNION ALL
SELECT 4,'Andy';
```

## Restore database

# SQLs

## select

```sql
select first_name, COUNT(first_name)
from Actor
where actor_id BETWEEN 100 AND 200
group by first_name;
```

```sql
# COUNT is a aggregate function, so we cannot use `where`, must use `having`
select first_name, COUNT(first_name)
from Actor
where actor_id BETWEEN 100 AND 200
group by first_name
having COUNT(first_name) >1;
```

## update

```sql
update Actor
set first_name='xxx'
where first_name='yyy';
```

## insert

```sql
inset into Actor (first_name, last_name)
values ('eee', 'fff');
```

## delete

```sql
delete from Actor where fisrt_name='xxx';
```

## join

### inner join
```sql
select st.StudentName, sc.ClassName
from StudentClass sc
INNER JOIN Students st ON st.StudentID = sc.StudentID
INNER JOIN Classes cl ON cl.ClassID = sc.ClassID
```

### left outer join

```sql
select st.StudentName, sc.ClassName
from StudentClass sc
LEFT JOIN Students st ON st.StudentID = sc.StudentID
LEFT JOIN Classes cl ON cl.ClassID = sc.ClassID
WHERE cl.ClassName IS NULL;
```

### right outer join
```sql
select st.StudentName, sc.ClassName
from StudentClass sc
RIGHT JOIN Students st ON st.StudentID = sc.StudentID
RIGHT JOIN Classes cl ON cl.ClassID = sc.ClassID
WHERE sc.StudentID IS NULL;
```

### cross join (Cartesian join)
Return the combination of rows in `table 1` with each row in `table 2`

```sql
select st.StudentName, sc.ClassName
from StudentClass sc
CROSS JOIN Students st;
```

### full outer join

(= left join + right join)

```sql
select st.StudentName, cl.ClassName
from Students st
full join StudentClass sc ON st.StudentID = sc.StudentID
full join Classes cl ON cl.ClassID = sc.ClassID
```