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

## Populate data in table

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

# insert

```sql
inset into Actor (first_name, last_name)
values ('eee', 'fff');
```

# delete

```sql
delete from Actor where fisrt_name='xxx';
```