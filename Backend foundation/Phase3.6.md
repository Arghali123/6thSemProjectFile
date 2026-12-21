# Lesson 3.6 — Entity Structure & Mapping

## Part 1: What is an Entity?
An Entity is a Java class that represents a table in a relational database.

For example, our AI Skill & Career Management Platform needs to store student information.

In PostgreSQL, we might have:

users table
|id	  |name	  |email|
|-----|-------|-----|
|1	|Ram	|ram@example.com|
|2	|Hari	|hari@example.com|

In Java, we represent this table using a User entity.
```
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;
}
```

Here is the mapping:
<div style="border:1px solid #e0e0e0; border-radius:16px; padding:16px 14px; max-width:860px; margin:auto; font-family:system-ui, sans-serif; color:#111; background:#fff;">

  <!-- Java section -->
  <div style="font-weight:700; font-size:17px; margin:0 0 10px 2px;">Java</div>

  <div style="background:#e8eefb; border-radius:12px; padding:14px 16px;">
    <code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">User.java</code>
    <ul style="margin:14px 0 0; padding-left:28px; line-height:2;">
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">id</code></li>
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">name</code></li>
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">email</code></li>
    </ul>
  </div>

  <!-- Arrow + badge -->
  <div style="text-align:center; margin:10px 0 14px;">
    <div style="color:#1b7f3b; font-size:24px; font-weight:700; line-height:1;">⇵</div>
    <span style="display:inline-block; background:#d5f0dc; color:#1b7f3b; font-size:13px; font-weight:700; padding:3px 12px; border-radius:999px; margin-top:6px;">Entity mapping</span>
  </div>

  <!-- PostgreSQL section -->
  <div style="font-weight:700; font-size:17px; margin:0 0 10px 2px;">PostgreSQL</div>

  <div style="background:#e3f2e6; border-radius:12px; padding:14px 16px;">
    <code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">users</code>
    <ul style="margin:14px 0 0; padding-left:28px; line-height:2;">
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">id</code></li>
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">name</code></li>
      <li><code style="background:#f4f4f4; padding:2px 6px; border-radius:4px; font-size:15px;">email</code></li>
    </ul>
  </div>

</div>


The important point:

**One Entity class generally represents one database table, and its persistent fields represent columns.**

## Part 2: Understanding Primary Keys and Foreign Keys
Before creating relationships between entities, we must understand two important database concepts.

### 2.1 Primary Key (PK)
A Primary Key uniquely identifies each record in a table.

Example:
|user_id (PK)	|name	|email|
|---------------|-------|-----|
|1	|Ram	|ram@example.com|
|2	|Hari	|hari@example.com|
|3	|Sita	|sita@example.com|

No two records should have the same primary key.

In JPA:
```
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long userId;
```

- `@Id` identifies the primary key.
- `@GeneratedValue` configures its generation strategy.
- `GenerationType.IDENTITY` uses database identity generation.

### 2.2 Foreign Key (FK)
A Foreign Key connects one table to another.

Suppose we have two tables:

`users`
|user_id (PK)|	name|
|------------|------|
|1	|Ram|
|2	|Hari|


`user_profiles`
|profile_id (PK)	|bio	|user_id (FK)|
|-------------------|-------|------------|
|101	|Java learner|	1|
|102	|React developer|	2|

Here, `user_id` in `user_profiles` references `user_id` in `users`.

This establishes a relationship between the tables.


Remember:
- `PK` uniquely identifies a record.
- `FK` references a record in another table.

## Part 3: Understanding Entity Relationships
Now comes one of the most important concepts in JPA.

In our project, a student can have multiple skills, and each skill record belongs to a particular student.

How do we represent these relationships in Java?

JPA provides four major relationship annotations.
#### Four types of entity relationships
1. **@OneToOne**

One record is associated with one record.

Example: User ↔ UserProfile

1. **@OneToMany**

One record is associated with multiple records.

Example: User → Multiple UserSkills

1. **@ManyToOne**

Multiple records are associated with one record.

Example: Multiple UserSkills → One User

1. **@ManyToMany**

Multiple records are associated with multiple records.

Example: Multiple Careers ↔ Multiple Skills

Let's understand each one.

### 3.1 One-to-One Relationship
Suppose each user has one profile, and each profile belongs to one user.

Database structure:

`users`
|user_id	|name|
|-----------|----|
|1	|Ram|
|2	|Hari|

`user_profiles`
|profile_id	|bio	|user_id|
|-----------|-------|-------|
|101	|Java learner|	1|
|102	|React developer|	2|

Here, one user has one profile.

Java implementation:

`User.java`
```
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    private String name;

    @OneToOne(mappedBy = "user")
    private UserProfile profile;
}
```

`UserProfile.java`
```
@Entity
@Table(name = "user_profiles")
public class UserProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long profileId;

    private String bio;

    @OneToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

Let's understand two important annotations.

`@OneToOne`

Defines a one-to-one relationship.

`@JoinColumn(name = "user_id")`

Specifies the foreign key column used to establish the relationship.

In this example, the `user_profiles` table owns the relationship because its user_id column stores the foreign key.

`mappedBy = "user"`

Tells JPA that the relationship is already managed by the user field in UserProfile.

It does not create another foreign key.

### 3.2 One-to-Many Relationship
This is particularly important for our project.

Imagine a student has multiple skills:
- Java
- React
- PostgreSQL
- Spring Boot

One User can have multiple UserSkill records.

Database representation:

`users`
|user_id	|name|
|-----------|----|
|1	|Ram|


`user_skills`
|id	|skill_name	|user_id (FK)|
|101|	Java|	1|
|102|	React|	1|
|103|PostgreSQL|	1|

Java implementation:

**User.java**
```
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    private String name;

    @OneToMany(mappedBy = "user")
    private List<UserSkill> skills = new ArrayList<>();
}
```

**UserSkill.java**
```
@Entity
@Table(name = "user_skills")
public class UserSkill {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String skillName;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

Let's understand:
- `@OneToMany`: One user can have multiple skill records.
- `@ManyToOne`: Multiple skill records can belong to one user.
- `List<UserSkill>`: Stores multiple UserSkill objects.
- `mappedBy` = "user": Refers to the user field inside UserSkill.
- `@JoinColumn`: Defines the foreign key column.

**Very important:** `mappedBy` refers to a Java field name, not a database column name.

In this example:
```
mappedBy = "user"
```

It refers to:
```
private User user;
```

inside `UserSkill.java`.

### 3.3 Many-to-One Relationship
We already saw this in the previous example.

Let's understand it independently.

Imagine multiple skill records belong to the same user.
```
UserSkill 1 ──┐
UserSkill 2 ──┼──> User 1
UserSkill 3 ──┘
```

The relationship is represented using:
```
@ManyToOne
@JoinColumn(name = "user_id")
private User user;
```

Notice that the foreign key is stored in the `user_skills` table.

**Important distinction:**

`@OneToMany` and `@ManyToOne` describe opposite sides of the same relationship.

### 3.4 Many-to-Many Relationship
Now consider skills and careers.

A career can require multiple skills, and the same skill can be required by multiple careers.

For example:
|Career	|Required skills|
|-------|---------------|
|Backend Developer|	Java, Spring Boot, PostgreSQL|
|Full Stack Developer|	Java, React, PostgreSQL|
|AI Developer|	Python, Machine Learning|

One career has many skills, and one skill can belong to many careers.



To represent this relationship, we use a junction table.

Database structure:

**careers**

|career_id	|career_name|
|-----------|-----------|
|1	|Backend Developer|
|2	|Full Stack Developer|


**skills**

|skill_id	|skill_name|
|-----------|----------|
|101	|Java|
|102	|React|
|103	|PostgreSQL|

**career_skills**

|career_id (FK)	|skill_id (FK)|
|---------------|-------------|
|1	|101|
|1	|103|
|2	|101|
|2	|102|
|2	|103|

Java implementation:

**Career.java**
```
@Entity
@Table(name = "careers")
public class Career {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long careerId;

    private String careerName;

    @ManyToMany
    @JoinTable(
        name = "career_skills",
        joinColumns = @JoinColumn(name = "career_id"),
        inverseJoinColumns = @JoinColumn(name = "skill_id")
    )
    private Set<Skill> skills = new HashSet<>();
}
```

**Skill.java**
```
@Entity
@Table(name = "skills")
public class Skill {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long skillId;

    private String skillName;

    @ManyToMany(mappedBy = "skills")
    private Set<Career> careers = new HashSet<>();
}
```

Understanding `@JoinTable`:
|Attribute	|Meaning|
|-----------|-------|
|name	|Junction table name|
|joinColumns|	Foreign key referencing the owning entity|
|inverseJoinColumns|	Foreign key referencing the other entity|

**A design consideration for our project:** If the relationship itself needs extra information, such as a required proficiency level or importance score, we should create a separate entity such as `CareerSkill` instead of using a simple `@ManyToMany`.

## Part 4: Understanding Owning Side and Inverse Side
This is an important JPA concept and often confusing for beginners.

In a bidirectional relationship, both entities know about each other.

However, only one side owns the database relationship.

Let's revisit:
```
// User.java
@OneToMany(mappedBy = "user")
private List<UserSkill> skills;
```

```
// UserSkill.java
@ManyToOne
@JoinColumn(name = "user_id")
private User user;
```

Here:
|Entity	|Role|
|-------|----|
|User	|Inverse side|
|UserSkill	|Owning side|

Why?

Because `UserSkill` contains the `@JoinColumn` that defines the foreign key.

The inverse side uses mappedBy.

**Remember this rule**

#### Owning side
Contains `@JoinColumn` and controls the relationship's foreign key mapping.

#### Inverse side
Contains `mappedBy` and refers to the owning side's Java field.


When saving a relationship, we should maintain both sides of a bidirectional association in our Java objects.

For example:
```
public void addSkill(UserSkill skill) {
    skills.add(skill);
    skill.setUser(this);
}
```

This keeps the in-memory relationship consistent.

## Part 5: What is a Bidirectional Relationship?
A bidirectional relationship means both entities can navigate to each other.

Consider:
```
// User.java
@OneToMany(mappedBy = "user")
private List<UserSkill> skills;
```

And:
```
// UserSkill.java
@ManyToOne
@JoinColumn(name = "user_id")
private User user;
```

Now:
- From User, we can access all its skills.
- From UserSkill, we can access its associated User.

This is called a bidirectional relationship.

### Why can this create a problem?
Imagine converting the User entity into JSON.

The process might look like this:
```
User
  |
  v
UserSkill
  |
  v
User
  |
  v
UserSkill
  |
  v
User
  |
  v
...
```

This can create infinite recursion during JSON serialization.

It can also cause a circular reference problem.

#### How do we solve it?
There are several approaches:
1. Use DTOs to control which data gets returned.
2. Use Jackson annotations such as `@JsonManagedReference` and `@JsonBackReference` when appropriate.
3. Use `@JsonIgnore` when a relationship should not be serialized.

**Our project approach:** We will primarily use DTOs rather than directly returning Entity objects from controllers.

This connects directly with what we learned in Module 2 about why DTOs are important.

## Part 6: Understanding Cascade Types
Suppose a user has three associated skill records.

Now imagine deleting that user.

Should the associated skills also be deleted?

This is where Cascade Types become useful.

Cascade determines whether certain persistence operations on one entity are propagated to related entities.

JPA provides:
|Cascade type	|Meaning|
|---------------|-------|
|PERSIST	|Propagates persist|
|MERGE	|Propagates merge|
|REMOVE	|Propagates remove|
|REFRESH|	Propagates refresh|
|DETACH	|Propagates detach|
|ALL	|Includes all cascade operations|

Example:
```
@OneToMany(
    mappedBy = "user",
    cascade = CascadeType.ALL
)
private List<UserSkill> skills = new ArrayList<>();
```

Here, operations such as persist, merge, and remove can propagate from User to its skills.

**Important:** Cascade should be selected based on the ownership and lifecycle of the data.

For example, deleting a user might justify deleting private user-specific skill records, but it should not automatically delete shared Skill records used by multiple users.

#### What is orphanRemoval?
Consider a user who removes one skill from their skill list.

If that skill record should no longer exist in the database, we can use:
```
@OneToMany(
    mappedBy = "user",
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
private List<UserSkill> skills = new ArrayList<>();
```

`orphanRemoval = true` means that when a managed child entity is removed from its parent's relationship, it can be deleted from the database at flush time.

It is different from cascade remove:
- `CascadeType.REMOVE:` Removing the parent propagates removal to children.
- `orphanRemoval:` Removing a child from the parent's association can delete that child.

We will use these features carefully when designing our real entities.

## Part 7: Understanding Fetch Types
Fetch Type determines when related entities are loaded from the database.

JPA provides two fetch strategies:
### 1. LAZY loading
Related data is loaded only when it is accessed.

Example:
```
@OneToMany(
    mappedBy = "user",
    fetch = FetchType.LAZY
)
private List<UserSkill> skills;
```

Suppose we retrieve a User.

Hibernate doesn't necessarily retrieve all the UserSkill records immediately.

When we access:
```
user.getSkills();
```

Hibernate can load the associated skills.

### 2. EAGER loading
Related data is fetched as part of loading the entity.

Example:
```
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "user_id")
private User user;
```

The related User is fetched eagerly when the UserSkill is loaded.
## LAZY vs EAGER
|LAZY	|EAGER|
|-------|-----|
|Loads related data when needed|	Loads related data eagerly|
|Can reduce unnecessary data retrieval|	Can retrieve data that isn't needed|
|Requires an active persistence context when unloaded relationships are accessed|	May increase query and memory costs|

#### Important default settings in JPA:
|Relationship	|Default fetch type|
|---------------|------------------|
|@OneToOne|	EAGER|
|@OneToMany	|LAZY|
|@ManyToOne|	EAGER|
|@ManyToMany|	LAZY|

For our application, we will generally prefer LAZY loading for relationships where immediate retrieval is unnecessary, and explicitly fetch the data needed for each use case.

## Part 8: Entity Design Best Practices
Before creating our actual project entities, let's understand some important practices.

**1. Use meaningful entity names**

Prefer:
```
User
UserSkill
Career
Skill
```

Avoid confusing names such as:
```
Data1
Table2
InfoObject
```

**2. Use wrapper types for entity IDs**

Prefer:
```
private Long userId;
```

Instead of:
```
private long userId;
```

A `Long` can be `null` before the database generates its ID.

**3. Initialize collection relationships**

Prefer:
```
private List<UserSkill> skills = new ArrayList<>();
```

This avoids a null collection when working with a newly created entity.

**4. Don't expose entities directly from controllers**

Use DTOs for API responses.

**5. Avoid unnecessary relationships**

Only establish entity relationships when they represent actual database relationships.

**6. Be careful with `Lombok @Data` on entities**

It generates `equals()`, `hashCode()`, and `toString()` methods that can cause problems with bidirectional relationships and lazy-loaded associations.

Prefer carefully designed getters, setters, constructors, and equality methods.

## Part 9: Our Project's Entity Mapping Design
Let's connect everything to our AI Skill & Career Management Platform.

Here is a conceptual relationship overview:

<div style="border:1px solid #e0e0e0; border-radius:16px; padding:14px 14px 12px; max-width:860px; margin:auto; font-family:system-ui, sans-serif; color:#111; background:#fff;">

  <!-- Title -->
  <div style="font-weight:700; font-size:19px; margin:2px 0 12px 2px;">Our domain entities</div>

  <!-- User -->
  <div style="background:#e8eefb; border-radius:12px; padding:18px 16px; text-align:center;">
    <div style="font-weight:700; font-size:17px;">User</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Student account and profile information</div>
  </div>

  <!-- Arrow -->
  <div style="text-align:center; color:#555; font-size:16px; margin:12px 0;">↓</div>

  <!-- UserSkill -->
  <div style="background:#e3f2e6; border-radius:12px; padding:18px 16px; text-align:center;">
    <div style="font-weight:700; font-size:17px;">UserSkill</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Skills associated with a particular student</div>
  </div>

  <!-- Divider -->
  <hr style="border:none; border-top:1px solid #e5e5e5; margin:18px 0;">

  <!-- Career + Skill side by side -->
  <div style="display:flex; gap:10px;">
    <div style="flex:1; background:#f1e8fa; border-radius:12px; padding:18px 16px; text-align:center;">
      <div style="font-weight:700; font-size:17px;">Career</div>
      <div style="font-size:15px; color:#555; margin-top:6px;">Career opportunities and paths</div>
    </div>
    <div style="flex:1; background:#faf3e0; border-radius:12px; padding:18px 16px; text-align:center;">
      <div style="font-weight:700; font-size:17px;">Skill</div>
      <div style="font-size:15px; color:#555; margin-top:6px;">Master skill catalogue</div>
    </div>
  </div>

  <!-- Footnote -->
  <div style="font-size:15px; color:#555; margin-top:10px;">
    Conceptual illustration only. We will finalize the exact entity relationships using our Module 2 database design.
  </div>

</div>


One important architectural distinction:
- `Skill` can represent a shared skill catalogue.
- `UserSkill` can represent a student's individual 
skill record, including their proficiency or assessment information.

These are different concepts, so we should not unnecessarily combine them into one entity.
