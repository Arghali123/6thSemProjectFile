# Module 2 — Lesson 2.13: Mapping Database Tables to Spring Boot JPA Entities

## 1. What is JPA Entity Mapping?

Remember our database table `users` from Lesson 2.12?

| user_id | user_name | email             |
| ------- | --------- | ----------------- |
| 1       | Ram       | ram\@example.com  |
| 2       | Sita      | sita\@example.com |

In PostgreSQL, this information is stored in a table. In Spring Boot, we can represent each row as a Java object.

<img src="./Phase2_Images/Phase2_fig4.PNG" alt="phase2 fig4" width="600"/>

Simple definition: JPA entity mapping connects a Java class to a database table and its fields to the table's columns.

Understand these three terms:

| Term      | Meaning                                                                              |
| --------- | ------------------------------------------------------------------------------------ |
| JPA       | Java standard for mapping and working with relational database data through objects. |
| Hibernate | A popular implementation of JPA that performs the object-relational mapping.         |
| Entity    | A Java class whose objects are mapped to database records.                           |

## 2. Our first entity: `User`

Let's create a Java class representing the `users` table.

```
package com.example.aiskill.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Table;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    private String userName;
    private String email;

    public User() {
    }

    public Long getUserId() {
        return userId;
    }

    public void setUserId(Long userId) {
        this.userId = userId;
    }

    public String getUserName() {
        return userName;
    }

    public void setUserName(String userName) {
        this.userName = userName;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

For this first lesson, focus on understanding the annotations rather than memorizing the code.

Important: This example uses Spring Boot 3 or later conventions with `jakarta.persistence` imports. If your project uses Spring Boot 4, its JPA setup may differ by dependency configuration, but the core entity concepts remain the same.

## 3. Understand the annotations

### `@Entity`

Marks the Java class as a JPA entity that Hibernate can map to a database table.

```
@Entity
public class User {
}
```

### `@Table(name = "users")`

Specifies the database table name explicitly.

```
@Table(name = "users")
```

Without this annotation, JPA uses its naming conventions to determine the table name.

### `@Id`

Identifies the primary key field.

```
@Id
private Long userId;
```

### `@GeneratedValue`

Configures how the primary key is generated.

```
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

`IDENTITY` commonly uses a database-generated identity value, such as a PostgreSQL identity column.

## 4. How do Java fields map to database columns?

By default, JPA maps fields to columns using its naming conventions and your project's configuration.

| Java field | Likely database column |
| ---------- | ---------------------- |
| `userId`   | `user_id`              |
| `userName` | `user_name`            |
| `email`    | `email`                |

The mapping from `userName` to `user_name` depends on the configured naming strategy. You can specify a column explicitly when needed:

```
@Column(name = "user_name")
private String userName;
```

To use `@Column`, add this import:

```
import jakarta.persistence.Column;
```

## 5. Why do we need JPA entities in our project?

Imagine a student registers on our AI Skill & Career Management Platform.

1. React sends the registration data to Spring Boot.
2. Spring Boot validates the data.
3. The backend creates a `User` Java object.
4. Hibernate persists the object to PostgreSQL through JPA.
5. The backend returns a response to React.

This makes it easier to work with database records as Java objects instead of writing raw SQL for every operation.


//Part 2
## Part 2: Mapping Fields and Columns

### 1. What is column mapping?

In our project, PostgreSQL stores data in tables, while Spring Boot works with Java objects.

Column mapping tells JPA how a Java field corresponds to a column in a database table.

For example:

Java entity — Spring Boot

`userName`

JPA / Hibernate mapping

PostgreSQL table — `users`

`user_name`

Both names can represent the same piece of information. The Java field uses camelCase, while the database column uses snake_case.

## 2. Understanding `@Column`

The `@Column` annotation lets us configure a database column from our Java entity.

Example:

```
@Column(name = "user_name", nullable = false)
private String userName;
```

Here's what each part means:

| Code                      | Meaning                                     |
| ------------------------- | ------------------------------------------- |
| `@Column`                 | Configures the column mapping               |
| `name = "user_name"`      | Specifies the PostgreSQL column name        |
| `nullable = false`        | The database column must not contain `NULL` |
| `private String userName` | Declares a Java field for the user's name   |

Important: `@Column` does not mean that you must manually write an SQL column. Depending on your JPA/Hibernate schema-generation configuration, Hibernate can use the mapping to create or update the database schema. In production, database migrations are generally safer than automatic schema updates.

## 3. Other important column options

| Option     | Example              | Purpose                                              |
| ---------- | -------------------- | ---------------------------------------------------- |
| `name`     | `name = "user_name"` | Specifies the database column name                   |
| `nullable` | `nullable = false`   | Disallows `NULL` values                              |
| `unique`   | `unique = true`      | Requests a uniqueness constraint                     |
| `length`   | `length = 100`       | Sets the column length for applicable string columns |

For example, our platform should not allow two accounts to use the same email address.

```
@Column(name = "email", nullable = false, unique = true)
private String email;
```

This expresses three requirements:

- The database column is called `email`.
- An email value is required.
- Duplicate email values are prohibited by the uniqueness constraint.

For reliable production behavior, ensure these constraints actually exist in the database, including when using migrations.

## 4. Let's build our `User` entity

Here is a beginner-friendly example based on our proposed database schema.

File structure

```
backend/
└── src/
    └── main/
        └── java/
            └── com/example/aiskill/
                └── entity/
                    └── User.java
```

`User.java`

```
package com.example.aiskill.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "user_id")
    private Long userId;

    @Column(name = "user_name", nullable = false, length = 100)
    private String userName;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    @Column(name = "phone_no", length = 20)
    private String phoneNo;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;

    public User() {
    }

    // Getters and setters can be generated by your IDE.
}
```

This example illustrates the column mappings from our proposed schema. The `createdAt` field would also need to be initialized by your application or another configured mechanism before inserting a user, since the column is non-nullable.

We will study generated IDs in Part 3, so you don't need to master that annotation yet.

## 5. Java types versus PostgreSQL types

JPA maps Java types to suitable database types.

| Java type       | Typical PostgreSQL type | Example                |
| --------------- | ----------------------- | ---------------------- |
| `Long`          | `BIGINT`                | User ID                |
| `String`        | `VARCHAR` or `TEXT`     | User name              |
| `Integer`       | `INTEGER`               | A whole-number value   |
| `Boolean`       | `BOOLEAN`               | `isCorrect`            |
| `LocalDateTime` | `TIMESTAMP`             | `createdAt`            |
| `BigDecimal`    | `NUMERIC` / `DECIMAL`   | Precise decimal values |

The exact SQL type depends on your database schema and JPA provider configuration. For example, a Java `String` does not always have to map to `VARCHAR`; it can also map to `TEXT`.

## 6. Database constraints versus application validation

These are related, but they solve different problems.

### Database constraint

The database enforces a rule even if an insert comes from a different application or SQL client.

Example: `email` must be unique.

### Application validation

Spring Boot checks incoming data before attempting to save it.

Example: rejecting an empty email field and returning a useful error message to React.

For example, `@Column(nullable = false)` is a database mapping constraint. By itself, it does not provide complete request validation.

Later, we can use Bean Validation annotations such as:

```
@NotBlank
@Email
private String email;
```

These annotations validate application data when validation is triggered, usually on a request DTO using `@Valid`. The database uniqueness constraint is still necessary because `@Email` does not prevent duplicate emails.


//Part 3


# **Lesson 2.13 — Part 3: Primary Keys and Generated IDs**

## **1. What is a primary key?**

A primary key is a column (or combination of columns) that uniquely identifies each row in a database table.

For example, our `users` table might contain:

| user_id | user_name | email              |
| ------- | --------- | ------------------ |
| 1       | Aarav     | aarav\@example.com |
| 2       | Sita      | sita\@example.com  |
| 3       | Ram       | ram\@example.com   |

Here, `user_id` is the primary key.

Why do we need it?

- Every user needs a unique identity in the database.
- We can find a particular user reliably.
- Other tables can refer to that user using a foreign key.
- Usernames or emails may change, but the ID can remain stable.

**Remember:** A primary key must be unique and cannot be `NULL`.

## **2. Mapping a primary key in JPA**

In our Java `User` entity, we use the `@Id` annotation to identify the primary key.

```
@Id
private Long userId;
```

This tells JPA:

> The `userId` field uniquely identifies each `User` entity.

But we also want PostgreSQL to generate the ID automatically. That's where `@GeneratedValue` comes in.

## **3. Understanding&#x20;**`@GeneratedValue`

Consider this mapping from our project:

```
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "user_id")
private Long userId;
```

Let's understand each annotation:

| Annotation                  | Purpose                                         |
| --------------------------- | ----------------------------------------------- |
| `@Id`                       | Marks the primary key                           |
| `@GeneratedValue`           | Configures automatic ID generation              |
| `GenerationType.IDENTITY`   | Uses a database identity column to generate IDs |
| `@Column(name = "user_id")` | Maps the Java field to the `user_id` column     |

When we create a new user, we generally do not provide the ID ourselves.

For example:

```
User user = new User();
user.setUserName("Aarav");
user.setEmail("aarav@example.com");

// We do not set userId manually.
```

When this entity is persisted, the database generates the ID according to the configured strategy.

## **4. ID generation strategies**

JPA provides different strategies for generating primary keys.

## **GenerationType.IDENTITY**

Simple and beginner-friendly

The database generates the ID when a new row is inserted.

Example:

```
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long userId;
```

PostgreSQL can use an identity column for this approach.

**Project example:** When a student registers, PostgreSQL generates their `user_id`.

## **GenerationType.SEQUENCE**

A database sequence generates the ID value.

Example:

```
@GeneratedValue(strategy = GenerationType.SEQUENCE)
private Long userId;
```

PostgreSQL supports sequences, which generate values independently of inserting a row.

**Project example:** A sequence can provide IDs for new users or other entities.

## **GenerationType.AUTO**

JPA chooses a generation strategy based on the persistence provider and database.

```
@GeneratedValue(strategy = GenerationType.AUTO)
private Long userId;
```

This is more provider-dependent, so we'll usually choose a specific strategy when we want predictable database behavior.

### **Quick comparison**

| Strategy   | How the ID is generated         |
| ---------- | ------------------------------- |
| `IDENTITY` | By the database identity column |
| `SEQUENCE` | By a database sequence          |
| `AUTO`     | Chosen by JPA/provider          |

For our beginner project, `IDENTITY` is a straightforward choice for the `users.user_id` primary key.

## **5. Why use&#x20;**`Long`**&#x20;instead of&#x20;**`int`**&#x20;for IDs?**

You may see both types in Java:

```
private int userId;
```

and

```
private Long userId;
```

For JPA entity IDs, we commonly use `Long`.

| `int`                   | `Long`               |
| ----------------------- | -------------------- |
| Primitive Java type     | Wrapper class        |
| Cannot represent `null` | Can represent `null` |
| Smaller numeric range   | Larger numeric range |

**Why does nullable matter?**

Before a new entity is saved, its generated ID may not exist yet. A `Long` can represent that missing value as `null`.

For example:

```
User user = new User();

// Before saving:
user.getUserId(); // null, if the field has no assigned ID
```

After the database generates the ID, JPA can populate the entity's ID field.

## **6. Our project mapping**

For the `users` table, our primary-key mapping looks like this:

```
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "user_id")
private Long userId;
```

Conceptually:

Spring Boot — Java entity

`Long userId`

JPA / Hibernate mapping

PostgreSQL — users table

`user_id BIGINT PRIMARY KEY GENERATED ...`

The exact SQL definition depends on your schema and generation strategy.

One important distinction: **JPA annotations describe the mapping; the database schema defines the actual constraint and generation behavior.** In production, we'll manage schema changes carefully using database migrations rather than relying on automatic schema updates.


## **Part 4: Mapping Foreign Keys using&#x20;**`@ManyToOne`**&#x20;and&#x20;**`@JoinColumn`

### **1. What is a foreign key?**

A **foreign key** is a column in one table that references the primary key of another table.

Let's use our project's database.

## **Our database example**

`users` table

| **user_id** | user_name |
| ----------- | --------- |
| 1           | Aarav     |
| 2           | Sita      |

`assessment_results` table

| **result_id** | **user_id** | score |
| ------------- | ----------- | ----- |
| 101           | 1           | 85    |
| 102           | 2           | 90    |

Here, `assessment_results.user_id` references `users.user_id`.

This means:

- User 1 has an assessment result with a score of 85.
- User 2 has an assessment result with a score of 90.
- The foreign key connects each result to its user.

### **2. How do we represent this relationship in Java?**

In PostgreSQL, we store the relationship using a foreign-key column:

```
user_id BIGINT REFERENCES users(user_id)
```

But in Java, instead of simply storing the user's ID as a number, JPA lets us represent the relationship using an object reference.

For example:

```
private User user;
```

This means an `AssessmentResult` entity can refer to a `User` entity.

To tell JPA that this is a many-to-one relationship, we use:

```
@ManyToOne
```

### **3. Understanding&#x20;**`@ManyToOne`

`@ManyToOne` describes a relationship where **many records in one table can refer to one record in another table**.

In our project:

- One user can have many assessment results.
- Each assessment result belongs to one user.

**One User**

user_id = 1

One user can have

**Result 101**

user_id = 1

**Result 103**

user_id = 1

Many assessment results → one user

The annotation belongs on the entity representing the **many** side: `AssessmentResult`.

### **4. Understanding&#x20;**`@JoinColumn`

The `@JoinColumn` annotation specifies which database column is used to connect the entities.

For our relationship:

```
@ManyToOne
@JoinColumn(name = "user_id")
private User user;
```

Let's understand it:

| Code                | Meaning                                            |
| ------------------- | -------------------------------------------------- |
| `@ManyToOne`        | Many assessment results can belong to one user     |
| `@JoinColumn`       | Specifies the foreign-key column                   |
| `name = "user_id"`  | The foreign-key column in `assessment_results`     |
| `private User user` | Stores the related user as a Java object reference |

**Important:** The `user` field is a Java object reference. The actual foreign key in PostgreSQL is still the `user_id` column.

### **5. Complete example:&#x20;**`AssessmentResult.java`

Our project has an `assessment_results` table with these fields:

- `result_id`
- `user_id`
- `assessment_id`
- `score`
- `completed_at`

For now, we'll focus only on mapping the relationship with `User`.

```
package com.example.aiskill.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "assessment_results")
public class AssessmentResult {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "result_id")
    private Long resultId;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;

    @Column(name = "score")
    private Integer score;

    public AssessmentResult() {
    }

    // Getters and setters can be generated by your IDE.
}
```

Notice that we do **not** write:

```
private Long userId;
```

Instead, we write:

```
private User user;
```

JPA understands that this relationship uses the `user_id` foreign-key column because of our annotations.

### **6. How does this work when saving data?**

Suppose we want to save an assessment result for user ID `1`.

Conceptually, we can do this:

```
User user = userRepository.findById(1L)
        .orElseThrow();

AssessmentResult result = new AssessmentResult();

result.setUser(user);
result.setScore(85);

assessmentResultRepository.save(result);
```

The important line is:

```
result.setUser(user);
```

We assign the related `User` object to the assessment result.

When JPA saves the result, it uses that user's ID for the `user_id` foreign-key column.

We'll learn about repositories and saving entities in a later part of this lesson. For now, focus on understanding the relationship mapping.

## **7. Quick summary**

| Database concept         | JPA annotation      |
| ------------------------ | ------------------- |
| Primary key              | `@Id`               |
| Foreign-key relationship | `@ManyToOne`        |
| Foreign-key column name  | `@JoinColumn`       |
| Related entity           | `private User user` |

Remember this simple rule:

**Database:** `assessment_results.user_id` references `users.user_id`.

**Java:** `AssessmentResult` has a `User` field mapped with `@ManyToOne` and `@JoinColumn`.

//Part 5
# 2. Lesson 2.13 — Part 5: Understanding @OneToMany
## 1. What is `@OneToMany`?
In our previous lesson, we learned:

- `@ManyToOne`: Many assessment results can belong to one user.

Now we'll learn the opposite side of the same relationship.

`@OneToMany` means **one record in a table can be associated with many records in another table.**

Our project example:
- One user can have many assessment results.
- Each assessment result belongs to one user.

## 2. Understanding the relationship
User entity
One user


Result 1

Result 2

Result 3

One User → Many Assessment Results

The relationship is:
|Entity	|Annotation|
|-------|----------|
|AssessmentResult|`@ManyToOne`|
|User	|`@OneToMany`|

## 3. Understanding `@OneToMany`
In our `User.java` entity, we can write:
```
@OneToMany(mappedBy = "user")
private List<AssessmentResult> assessmentResults;
```

Let's understand each part:
|Code	|Meaning|
|-------|-------|
|`@OneToMany`|One user can have many assessment results|
|`mappedBy = "user"`|	Refers to the user field in AssessmentResult|
|`List<AssessmentResult>`|Stores a collection of assessment result objects|

**Important:** `mappedBy = "user"` refers to the Java field name in the other entity, not the PostgreSQL column name `user_id`.

## 4. How do both entities work together?
Let's look at the simplified code.

File 1: AssessmentResult.java
```
@Entity
@Table(name = "assessment_results")
public class AssessmentResult {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long resultId;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

File 2: User.java
```
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    private String userName;

    @OneToMany(mappedBy = "user")
    private List<AssessmentResult> assessmentResults;
}
```
Notice that:
- AssessmentResult contains @ManyToOne.
- User contains @OneToMany.
- Both represent the same database relationship.

## 5. What does `mappedBy` actually do?
This is the most important concept in today's lesson.

You might wonder:

**If both entities contain relationship annotations, do we need two foreign keys?**

No!

The foreign key exists only in the `assessment_results` table.
```
users
-----
user_id (PK)
user_name

        |
        | One-to-Many
        |
        v

assessment_results
------------------
result_id (PK)
user_id (FK)
score
```

`mappedBy = "user"` tells JPA that the `User` entity is the inverse side of the relationship.

The `AssessmentResult.user` field owns the relationship because it maps the actual foreign-key column using `@JoinColumn`.

**Remember:**
- `@JoinColumn` identifies the foreign-key column.
- `mappedBy` tells JPA which existing relationship field manages that foreign key.
- `@OneToMany` does not create another foreign-key column.

## 6. When should we use `@OneToMany?`
In our project, we can use it for these relationships:
|One side	|Many side	|Relationship|
|-----------|-----------|------------|
|User	|Assessment Results|	1:M|
|Assessment|	Assessment Questions|	1:M|
|Assessment Question|	Answer Options|	1:M|

For example:

One assessment can contain multiple questions.
```
@OneToMany(mappedBy = "assessment")
private List<AssessmentQuestion> questions;
```

Here, `assessment` must be the corresponding Java field inside AssessmentQuestion.

We'll map these additional relationships when we work with the relevant entities.

#### One important rule to remember:
In our bidirectional User–AssessmentResult relationship, AssessmentResult owns the relationship because it contains the foreign key.

//Part 6 and 7
# Part 6 — Many-to-Many Relationships
A `Many-to-Many` relationship means:
- One User can have many Skills.
- One Skill can belong to many Users.
For example, a student can know Java, React, and SQL. At the same time, many students can know Java.

In our database, we use a junction table named `user_skills`:

|Table	|Columns|
|-------|-------|
|`users	`|`user_id (PK)`|
|`skills`	|`skill_id (PK)`|
|`user_skills`|`user_id (FK), skill_id (FK), proficiency_level`|

The `user_skills`table connects Users and Skills.

#### Why do we need this table?
A relational database cannot directly store a many-to-many relationship in just one foreign-key column. The junction table breaks it into two one-to-many relationships:
1. User → UserSkills
2. Skill → UserSkills

# Part 7 — Mapping Junction Tables in Spring Boot
Because our `user_skills` table contains an additional field `(proficiency_level)`, we should map it as its own entity rather than using only `@ManyToMany`.
### 1. UserSkill entity
```
@Entity
@Table(name = "user_skills")
public class UserSkill {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;

    @ManyToOne
    @JoinColumn(name = "skill_id")
    private Skill skill;

    private String proficiencyLevel;
}
```

For simplicity, this example uses a separate id primary key. The database design can alternatively use a composite primary key `(user_id, skill_id)`.

### 2. User entity
```
@OneToMany(mappedBy = "user")
private List<UserSkill> userSkills;
```

### 3. Skill entity
```
@OneToMany(mappedBy = "skill")
private List<UserSkill> userSkills;
```

### Understand the mapping
**User**

One user can have many UserSkill records.

**UserSkill (junction entity)**

Stores the user, skill and proficiency level.

**Skill**

One skill can appear in many UserSkill records.

The important idea: `UserSkill` connects both entities through two `@ManyToOne` relationships.

### Other junction tables in our project
We can use the same approach for:
|Junction entity|	Connects	|Additional field|
|---------------|---------------|----------------|
|CareerSkill|	Career ↔ Skill|	requiredLevel|
|ResourceSkill|	LearningResource ↔ Skill|	(optional metadata)|
|UserSkill|	User ↔ Skill|	proficiencyLevel|

**Important:** Since `UserSkill` has extra data, such as `proficiencyLevel`, mapping it as a separate entity is more suitable than a simple `@ManyToMany`.

One database improvement: if we use the generated id in `UserSkill`, add a unique constraint on `(user_id, skill_id)` so the same skill isn't accidentally assigned to the same user twice.

//Part 8,9 and 10

## **Part 8 — JSON Serialization Pitfalls**

When Spring Boot returns an entity as JSON, relationships can cause problems.

Consider this relationship:

- `User` contains a list of `UserSkill`.
- Each `UserSkill` contains a reference back to `User`.

This creates a circular reference:

`User → UserSkill → User → UserSkill → ...`

It can cause infinite JSON serialization or a serialization error.

**Beginner-friendly solution: use DTOs.**

Instead of directly returning JPA entities from your API, create a DTO containing only the information the frontend needs.

Example:

```
public class UserResponseDTO {
    private Long userId;
    private String userName;
}
```

Your API can return this DTO instead of the complete `User` entity.

**Remember:** DTOs help control the JSON response and prevent exposing unnecessary entity relationships or sensitive fields such as `passwordHash`.

## **Part 9 — Spring Data JPA Repositories**

A repository handles database operations for an entity.

For example, we create `UserRepository` to perform operations on the `users` table.

```
@Repository
public interface UserRepository
        extends JpaRepository<User, Long> {
}
```

Here:

- `JpaRepository` provides ready-made database methods.
- `User` is the entity.
- `Long` is the type of its primary key.

Common methods:

| Method           | Purpose                   |
| ---------------- | ------------------------- |
| `save(user)`     | Save or update a user     |
| `findById(id)`   | Find user by ID           |
| `findAll()`      | Retrieve all users        |
| `deleteById(id)` | Delete user by ID         |
| `existsById(id)` | Check whether user exists |

We can create similar repositories:

- `SkillRepository`
- `UserSkillRepository`
- `AssessmentRepository`
- `AssessmentResultRepository`

For example:

```
public interface SkillRepository
        extends JpaRepository<Skill, Long> {
}
```

Spring Data JPA automatically provides the basic database operations. You don't need to write SQL for every CRUD operation.

## **Part 10 — Practical Entity Mapping**

Let's connect everything using our project entities.

### **Suggested package structure**

```
com.project
 ├── entity
 │    ├── User.java
 │    ├── Skill.java
 │    └── UserSkill.java
 ├── repository
 │    ├── UserRepository.java
 │    └── SkillRepository.java
 └── dto
      └── UserResponseDTO.java
```

### **How the relationships fit together**

| Entity      | Relationship                | Mapping      |
| ----------- | --------------------------- | ------------ |
| `User`      | One User → many UserSkills  | `@OneToMany` |
| `Skill`     | One Skill → many UserSkills | `@OneToMany` |
| `UserSkill` | Many UserSkills → one User  | `@ManyToOne` |
| `UserSkill` | Many UserSkills → one Skill | `@ManyToOne` |

Example `User.java`:

```
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name", nullable = false)
    private String userName;

    @OneToMany(mappedBy = "user")
    private List<UserSkill> userSkills;
}
```

Example `UserSkill.java`:

```
@Entity
@Table(name = "user_skills")
public class UserSkill {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;

    @ManyToOne
    @JoinColumn(name = "skill_id")
    private Skill skill;

    private String proficiencyLevel;
}
```

`Skill.java` follows the same pattern as `User.java`, with its own `skillId` and `@OneToMany(mappedBy = "skill")`.

*Note:* These examples use a generated `id` for `UserSkill` to keep the mapping straightforward. Our earlier database draft used a composite primary key (`user_id`, `skill_id`); the final JPA mapping must match whichever primary-key design we choose.

### **Complete data flow**

**React frontend**

Sends request

**Spring Boot Controller**

Receives request

**Service**

Applies business logic

**Repository**

Uses Spring Data JPA

**PostgreSQL**

Stores the data

The repository communicates with the database through JPA/Hibernate. The controller should generally return DTOs rather than exposing entity objects directly.
