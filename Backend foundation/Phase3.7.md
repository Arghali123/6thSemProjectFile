# **Lesson 3.7 — Repository Layer**

## **1. What is the Repository Layer?**

The Repository Layer is responsible for communicating with the database.

It handles database operations such as:

- Saving records.
- Retrieving records.
- Updating records.
- Deleting records.
- Finding records using specific conditions.

Instead of writing SQL queries for every basic database operation, Spring Data JPA provides repository interfaces that simplify database access.

**Simple definition:** The Repository Layer acts as a bridge between the Service Layer and the database.

## **2. Where does the Repository Layer fit?**

Let's revisit our backend architecture:

**React Frontend**

User interface

**Controller Layer**

Receives HTTP requests

**Service Layer**

Business logic

**Repository Layer**

Database operations

**PostgreSQL Database**

Stores application data

### **Example workflow**

Imagine a student registers on our AI Skill & Career Management Platform.

1. React sends a registration request.
2. Controller receives the request.
3. Service checks the registration rules.
4. Repository saves the new user.
5. PostgreSQL stores the user record.

Notice that the Service Layer decides *what should happen*, while the Repository Layer handles *database access*.

## **3. What is Spring Data JPA?**

Spring Data JPA is a Spring framework module that simplifies database access using JPA.

It provides repository interfaces so we don't have to manually implement common database operations.

For example, without Spring Data JPA, we might write repetitive code for:

- Opening database connections.
- Executing SQL statements.
- Mapping database rows to Java objects.
- Handling database results.

Spring Data JPA automates much of this work through repository abstractions.

## **4. Understanding JpaRepository**

This is the most important concept in today's lesson.

`JpaRepository` is an interface provided by Spring Data JPA.

When our repository interface extends `JpaRepository`, we automatically get common database operations.

### **Example: UserRepository**

First, let's assume we already have our `User` entity.

```
package com.aiskillplatform.repository;

import com.aiskillplatform.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {

}
```

Let's understand this line:

```
public interface UserRepository
        extends JpaRepository<User, Long>
```

| Part             | Meaning                               |
| ---------------- | ------------------------------------- |
| `UserRepository` | Our repository interface              |
| `JpaRepository`  | Spring Data JPA interface             |
| `User`           | Entity this repository manages        |
| `Long`           | Data type of the entity's primary key |

**Important:** We don't need to create a class implementing `UserRepository`.

Spring Data JPA automatically generates the implementation at runtime.

## **5. Built-in CRUD Operations**

By extending `JpaRepository`, we get several useful methods.

CRUD stands for:

- Create
- Read
- Update
- Delete

Let's understand the most commonly used methods.

| Method           | Purpose                                       |
| ---------------- | --------------------------------------------- |
| `save(entity)`   | Saves a new entity or updates an existing one |
| `findById(id)`   | Finds an entity using its ID                  |
| `findAll()`      | Retrieves all entities                        |
| `existsById(id)` | Checks whether an entity exists               |
| `deleteById(id)` | Deletes an entity using its ID                |
| `count()`        | Counts all records                            |

### **Example usage**

```
// Save a user
User user = new User();
user.setName("Alex");
user.setEmail("alex@example.com");

userRepository.save(user);

// Find user by ID
Optional<User> result = userRepository.findById(1L);

// Retrieve all users
List<User> users = userRepository.findAll();

// Check whether user exists
boolean exists = userRepository.existsById(1L);

// Delete user
userRepository.deleteById(1L);
```

Notice that we didn't write any SQL query.

Spring Data JPA handles the database interaction through Hibernate.

**Important detail:** `save()` can insert or update depending on the entity's persistence state. It is not simply an SQL `UPDATE` method.

## **6. Custom Query Methods — Derived Queries**

What if we want to find a user using their email instead of their ID?

For example:

```
SELECT * FROM users WHERE email = 'alex@example.com';
```

We can create a repository method using a naming convention.

```
public interface UserRepository
        extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

}
```

That's it!

Spring Data JPA understands the method name `findByEmail()` and derives the query from it.

### **More examples**

```
List<User> findByName(String name);

Optional<User> findByEmail(String email);

boolean existsByEmail(String email);

List<User> findByNameContaining(String keyword);

List<User> findByNameAndEmail(String name, String email);
```

Some useful naming keywords:

| Keyword      | Meaning                              |
| ------------ | ------------------------------------ |
| `findBy`     | Retrieve matching records            |
| `existsBy`   | Check whether matching records exist |
| `countBy`    | Count matching records               |
| `deleteBy`   | Delete matching records              |
| `Containing` | Match values containing given text   |
| `And`        | Combine conditions                   |
| `Or`         | Match either condition               |

**Remember:** Derived query method names must refer to actual Java entity properties, not arbitrary database column names.

## **7. Using @Query for Custom Queries**

Sometimes a query is too complex or doesn't fit conveniently into a derived method name.

For that, Spring Data JPA provides `@Query`.

Example:

```
@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> findUserByEmail(@Param("email") String email);
```

Let's understand:

- `@Query` defines a custom query.
- `SELECT u FROM User u` selects User entities.
- `:email` is a named parameter.
- `@Param("email")` connects the method argument to that parameter.

**Important:** This is JPQL, not SQL.

JPQL works with entity names and Java entity properties rather than directly using database table and column names.

For native SQL, we can use:

```
@Query(
    value = "SELECT * FROM users WHERE email = :email",
    nativeQuery = true
)
Optional<User> findUserByEmailNative(@Param("email") String email);
```

Use derived queries for simple operations and `@Query` when you need more control.

## **8. Pagination and Sorting**

Imagine our platform has 10,000 registered users.

Should we retrieve all 10,000 records whenever an administrator opens the user list?

No! That would be inefficient.

Instead, we can retrieve records page by page.

Spring Data JPA supports pagination and sorting.

### **Pagination example**

```
Pageable pageable = PageRequest.of(0, 10);

Page<User> users = userRepository.findAll(pageable);
```

Explanation:

- `0` means the first page.
- `10` means retrieve up to 10 users.
- `Page<User>` contains the records and pagination metadata.

### **Sorting example**

```
Sort sort = Sort.by("name").ascending();

List<User> users = userRepository.findAll(sort);
```

This retrieves users sorted by their `name` property in ascending order.

You can combine pagination and sorting:

```
Pageable pageable = PageRequest.of(
    0,
    10,
    Sort.by("name").ascending()
);

Page<User> users = userRepository.findAll(pageable);
```

Pagination will be especially useful when our platform displays:

- User lists.
- Skill catalogues.
- Career recommendations.
- Admin dashboards.

## **9. Repository Layer Best Practices**

Keep these rules in mind while building our project:

1. Create separate repository interfaces for separate entities.
2. Extend `JpaRepository` when you need standard JPA database operations.
3. Keep business logic out of repositories.
4. Use derived queries for simple database lookups.
5. Use `@Query` for more complex queries.
6. Use pagination when retrieving large collections.
7. Return appropriate types such as `Optional<T>`, `List<T>`, and `Page<T>`.

One important distinction:

| Layer      | Responsibility                               |
| ---------- | -------------------------------------------- |
| Controller | Handles HTTP requests and responses          |
| Service    | Handles business rules and application logic |
| Repository | Handles database access                      |

For example, checking whether a user's email is already registered is a business rule handled by the Service Layer. The repository can provide `existsByEmail()` to perform the database lookup.

## **10. Practical implementation for our project**

Our package structure already contains a `repository` package.

We will eventually create repositories like these:

```
repository/
├── UserRepository.java
├── UserSkillRepository.java
├── SkillRepository.java
├── CareerRepository.java
└── UserProfileRepository.java
```

Let's start with `UserRepository.java`:

```
package com.aiskillplatform.repository;

import com.aiskillplatform.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository
        extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    boolean existsByEmail(String email);

}
```

Make sure:

- Your `User` entity is in the `entity` package.
- Your `UserRepository` is in the `repository` package.
- The `Long` type matches the primary key type in your `User` entity.
- The `email` property exists in your `User` entity.
