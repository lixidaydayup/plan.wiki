
### select

```sql
select name,age from person where id = 5;
```

```sql
select name from person where age > 20;
```

```sql
select person.name, person.age, address.street from person left out join address on person.address_id = address.address_id 
```


### insert

```sql
insert into person(name,age) values ("lixi",23);
```

### delete

```sql
delete from person where name = 'lixi';
```


### update 

```sql
update person set age=23, name='lixi' where age=24 and name='lixi2';
```