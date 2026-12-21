# Lesson 3.5 — Understanding JPA & Hibernate

By the end of this lesson, you should understand:
1. What ORM means.
2. What JPA is.
3. What Hibernate is.
4. How Java objects map to database tables.
5. How EntityManager works.
6. How Hibernate performs CRUD operations.
7. The difference between JPA, Hibernate, and JDBC.

## Part 1: The problem ORM solves
Imagine our project has a student named Ram.

We want to save his information in PostgreSQL.

In Java, we might represent him like this:
```
public class Student {

    private Long id;
    private String name;
    private String email;
}
```

But PostgreSQL stores information in tables:
|id	  |name	     |email  |
|-----|----------|-------|
|1	|Ram	|ram@example.com|

Here is the problem:
- Java works with objects and classes.
- PostgreSQL works with tables, rows, and columns.

How do we convert Java objects into database records and database records back into Java objects?

This is where **ORM** comes in.

## Part 2: What is ORM?
ORM stands for **Object Relational Mapping**.

ORM is a technique that maps Java objects to relational database tables.

For example:
<img src="./Phase3_Images/RAG6_Fig1.PNG" alt="RAG6 Fig1"/>

ORM handles the conversion between Java objects and database records.

### Why do we need ORM?
Without ORM, we would need to write many SQL queries and manually map query results to Java objects.

With ORM, we can work with Java objects while the ORM framework handles much of the database interaction.

Example:

Instead of manually writing SQL for every operation, we can use Java:
```
studentRepository.save(student);
```

Hibernate handles the corresponding database operation.

Note that ORM does not eliminate SQL. Hibernate generates SQL behind the scenes.

## Part 3: What is JPA?
JPA stands for **Java Persistence API**. In modern Java, it is also referred to as Jakarta Persistence.

JPA is a specification that defines how Java applications should manage relational database operations using ORM.

Think of JPA as a set of rules or standards.

It defines:
- How Java classes represent database tables.
- How objects are persisted.
- How database relationships are managed.
- How queries are executed.
- How entities are retrieved, updated, and deleted.

**Important:** JPA is not a database and does not perform database operations by itself. It needs an implementation.

## Part 4: What is Hibernate?
Hibernate is an ORM framework and an implementation of the JPA specification.

It provides the actual functionality required to map Java objects to database tables.

For example, Hibernate can:
- Generate SQL queries.
- Insert Java objects into PostgreSQL.
- Retrieve database records as Java objects.
- Update existing records.
- Delete records.
- Manage entity relationships.

Understanding the relationship

<img src="./Phase3_Images/RAG6_Fig2.PNG" alt="RAG6 Fig2"/>

Let's distinguish them:
|Technology|	What it is|
|----------|--------------|
|JPA	|Specification|
|Hibernate	|JPA implementation and ORM framework|
|Spring Data JPA|Spring abstraction that simplifies repository-based database access|
|PostgreSQL	|Relational database|

Remember this distinction because it is frequently asked in technical interviews.

## Part 5: How does Java Entity map to a database table?
Let's take an example from our project.

Suppose we want to store student information.

First, we create a Java class called Student.
```
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;
}
```

Let's understand the annotations.

#### 1. `@Entity`

Tells JPA that this Java class represents a persistent entity.

Hibernate can use this class to map objects to database records.

#### 2. `@Table(name = "students")`

Specifies the database table name.

In this case:
```
Student.java → students table
```

#### 3. `@Id`

Specifies the primary key of the entity.

#### 4. `@GeneratedValue`

Defines how the primary key is generated.

For example:
```
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

Uses the database's identity-generation mechanism.

#### 5. `private String name`

Represents a database column.

Similarly, `email` represents another column.

The mapping looks like this:

<img src="./Phase3_Images/RAG6_Fig3.PNG" alt="RAG6 Fig3"/>

The exact SQL types can depend on the mappings and database dialect.

We will study entity annotations and relationships in detail in Lesson 3.6.

## Part 6: What is EntityManager?
`EntityManager` is an important JPA interface.

It manages the lifecycle of entities and provides operations for interacting with the persistence context.

For example:
```
entityManager.persist(student);
```

This makes a new entity managed by the persistence context.

Other important operations include:
|Method	|Purpose|
|-------|-------|
|persist()|Makes a new entity persistent|
|find()|	Finds an entity by primary key|
|merge()|Copies detached entity state into a managed entity|
|remove()|Marks a managed entity for deletion|
|createQuery()|Creates a JPQL query|

You don't need to memorize all these methods yet.

For our project, Spring Data JPA repositories will handle most common database operations, so we won't need to use EntityManager directly very often.

## Part 7: Understanding Hibernate CRUD operations
CRUD means:
- Create
- Read
- Update
- Delete
These are the four basic database operations.

Let's understand them using our student example.
#### C Create
Save a new student into PostgreSQL.
```
studentRepository.save(student);
```

#### R Read
Retrieve a student from PostgreSQL.
```
studentRepository.findById(1L);
```

#### U Update
Modify an existing student.
```
student.setName("Ram Kumar");
studentRepository.save(student);
```

#### D Delete
Delete an existing student.

```
studentRepository.deleteById(1L);
```


Notice that we are using `studentRepository` here.

Spring Data JPA provides these repository methods, and Hibernate performs the underlying ORM work.

For updates, a managed entity can also be updated automatically through JPA dirty checking within a transaction, without explicitly calling `save()` again.

## Part 8: What happens behind the scenes?
Let's imagine a student registers on our platform.

The application receives:
```
{
  "name": "Ram",
  "email": "ram@example.com"
}
```

The backend creates a Student object.
```
Student student = new Student();

student.setName("Ram");
student.setEmail("ram@example.com");
```

Then:
```
studentRepository.save(student);
```

What happens?
1. **Spring Data JPA**
   
   Receives the repository save operation.
2. **Hibernate**
   
   Manages the entity and prepares the database operation.
3. **JDBC Driver**
   
   Sends the generated SQL to PostgreSQL.
4. **PostgreSQL**
   
   Executes the SQL and stores the student record.
5. **Result**
   
   The persisted student can be returned to the application.
For a new entity, Hibernate may generate SQL similar to:
```
INSERT INTO students (name, email)
VALUES ('Ram', 'ram@example.com');
```

This is the basic working principle of ORM.

## Part 9: JPA vs Hibernate vs JDBC
One more important comparison.
|Feature	|JDBC	|JPA	|Hibernate|
|-----------|-------|-------|---------|
|Type	|Java database API|	Specification|	ORM implementation|
|SQL handling|	Usually manual|	Depends on implementation|	Generates SQL|
|Object mapping|	Usually manual|	Defines mapping standards|	Implements mapping|
|Database operations|	Direct SQL execution|	Persistence API	|ORM operations|
Remember:
- JDBC provides low-level database connectivity.
- JPA defines persistence rules.
- Hibernate implements JPA and handles ORM.
- Spring Data JPA makes repository development easier.

## Part 10: Practical understanding
Before moving to the next lesson, make sure you can explain this complete process:
```
Java Object
    |
    v
JPA Entity
    |
    v
Hibernate ORM
    |
    v
Generated SQL
    |
    v
JDBC Driver
    |
    v
PostgreSQL Database
```

For now, you don't need to create a new Entity or Repository. We will implement those in Lessons 3.6 and 3.7.

Your task is to revisit the Student example and identify:
- Which annotation makes Student an Entity?
- Which annotation identifies the primary key?
- Which component generates SQL?
- Which component executes SQL against PostgreSQL?
