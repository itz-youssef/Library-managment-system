# Library Management System | Java OOP

A console-based library simulation focused on object-oriented modeling, catalog operations and membership-based borrowing limits.

## What it implements

- Register a user and select Free (2 books), Standard (10) or Premium (20) membership.
- Add, remove and display books; search by title, author or publication year.
- Borrow and return books while tracking availability and the user's borrowing limit.
- Inspect the user profile and change membership from a menu.

## Source layout

- [`main2.java`](main2.java) — User and book entities, library operations, membership rules and menu entry point.

## Getting started

With a JDK installed, run from the repository root:

```bash
javac main2.java
java main2
```

## Scope and limitations

The current system models a single user and stores books in memory. It has no database, multi-user server or production authentication.
