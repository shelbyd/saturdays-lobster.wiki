Creating Nodes
---

```
create node user:User:Admin{username: 'Bob', password: 'abd29012e3f78'}
create node user[User,Admin]{username: 'Bob', password: 'abd29012e3f78'}
insert user:User{username: 'Bob', password: 'abd29012e3f78'}
```

Retrieving nodes
---

```
select user:User{username: 'Bob'} return user.password
select user.password from user:User{username: 'Bob'}
select user.password from :User{username: 'Bob'} as user
```

Creating Relationships
---

```
?
```

Questions?
---

- Semicolons or no?
