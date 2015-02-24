Setup
---

You've joined a new project and they're using a graph database.
There are nodes, relationships, properties, and labels. (Explain the purpose of these)

Domain Model
---

Nodes:

- User { username, password }
- Book { title, page_count }
- Author { name, age }

Relationships:

- Likes (User -> Book) { created_at, magnitude }
- Wrote (Author -> Book) { written_at }

Questions About Syntax
---

1. How do you create a new user?
1. How do you find a user with a specific username?
1. How do you say "User with the username 'Bob' likes the book 'To Kill a Mockingbird'"?
1. How do you find all books Bob likes?
1. How do you find all users that like a book?
1. How do you remove a like?
1. How do you find all the authors that wrote all the books that Bob has liked?
1. How do you specify that one of these read queries will be run often so it can be optimized?
1. How do you find all the users that like both of 2 specific books?
1. How do you find all the users that like either of 2 specific books?
1. How do you find a user with one of many usernames?
1. How do you say usernames must be unique?

General Questions
---

1. Schema or no schema?
