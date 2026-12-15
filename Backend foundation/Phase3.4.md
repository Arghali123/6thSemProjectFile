# Lesson 3.4 — PostgreSQL Connection
In progress
Now we will connect our Spring Boot backend to PostgreSQL.

This is an important milestone because our backend will finally be able to communicate with our actual project database.

## Part 1: Understand how Spring Boot connects to PostgreSQL

First, let's understand the communication flow.
<div style="max-width:620px; margin:auto; font-family:system-ui, sans-serif; text-align:center; color:#111;">

  <div style="background:#e8eefb; border-radius:12px; padding:18px 16px;">
    <div style="font-weight:700; font-size:17px;">Spring Boot Application</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Our backend application</div>
  </div>

  <div style="font-size:24px; color:#555; margin:8px 0;">⇵</div>

  <div style="background:#e3f2e6; border-radius:12px; padding:18px 16px;">
    <div style="font-weight:700; font-size:17px;">Spring Data JPA / Hibernate</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Manages Java objects and database operations</div>
  </div>

  <div style="font-size:24px; color:#555; margin:8px 0;">⇵</div>

  <div style="background:#fbf4e0; border-radius:12px; padding:18px 16px;">
    <div style="font-weight:700; font-size:17px;">PostgreSQL JDBC Driver</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Allows Java to communicate with PostgreSQL</div>
  </div>

  <div style="font-size:24px; color:#555; margin:8px 0;">⇵</div>

  <div style="background:#e8eefb; border-radius:12px; padding:18px 16px;">
    <div style="font-weight:700; font-size:17px;">PostgreSQL Database</div>
    <div style="font-size:15px; color:#555; margin-top:6px;">Stores our application data</div>
  </div>

</div>

Let's understand the responsibilities:
|Component	|Responsibility|
|-----------|--------------|
|Spring Boot|Runs our backend|
|Spring Data JPA|Provides database access abstractions|
|Hibernate	|JPA implementation that handles ORM|
|PostgreSQL Driver|Enables Java-to-PostgreSQL communication|
|PostgreSQL|Stores application data|

**Important:** JPA is a specification, Hibernate is an implementation of that specification, and Spring Data JPA simplifies working with JPA.

## Part 2: Create our project database
Before connecting Spring Boot, we need a database in PostgreSQL.

We will use:
### Database configuration
|Property	|Value|
|-----------|-----|
|Database name|ai_skill_db|
|Host	|localhost|
|Port	|5432|
|Username|Your PostgreSQL username|
|Password|Your PostgreSQL password|

#### Option A: Using pgAdmin
1. Open pgAdmin.
2. Connect to your PostgreSQL server.
3. Right-click Databases.
4. Select Create → Database.
5. Enter ai_skill_db.
6. Click Save.



#### Option B: Using SQL
You can also open the PostgreSQL Query Tool and execute:
```
CREATE DATABASE ai_skill_db;
```

To verify:
```
SELECT datname
FROM pg_database;
```

You should find `ai_skill_db` in the result.

## Part 3: Verify PostgreSQL Driver dependency
Open your `pom.xml`.

You should already have this dependency because we selected PostgreSQL Driver in Spring Initializr.
```
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

What does `runtime` mean here?

It means the driver is needed when the application runs, rather than for compiling our Java source code.

If this dependency is missing, add it and reload Maven.

## Part 4: Configure PostgreSQL in application.properties
Now open:

`src/main/resources/application.properties`

Add the following configuration:
```
spring.application.name=ai-skill-platform

server.port=8080

# PostgreSQL Configuration
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Let's understand the important properties.

#### 1. Database URL
```
spring.datasource.url=${DB_URL}
```

This tells Spring Boot which database to connect to.

The actual environment variable will contain:
```
jdbc:postgresql://localhost:5432/ai_skill_db
```


#### 2. Database username
```
spring.datasource.username=${DB_USERNAME}
```

Provides the PostgreSQL username.

#### 3. Database password
```
spring.datasource.password=${DB_PASSWORD}
```

Provides the PostgreSQL password.

#### 4. Hibernate DDL Auto
```
spring.jpa.hibernate.ddl-auto=update
```

This controls how Hibernate manages database schemas.

For development, `update `can automatically create or update tables based on our entity classes.

Other options include:
|Value	|Meaning|
|-------|-------|
|`none`	|No automatic schema changes|
|`validate`|Checks whether entity mappings match the database schema|
|`update`|	Updates the schema without intentionally dropping existing data|
|`create`|	Creates the schema on startup|
|`create-drop`	|Creates the schema and drops it when the application shuts down|

For now, we will use `update` during local development.

**Production warning:** We should eventually use controlled database migrations, such as Flyway, instead of relying on Hibernate `update` for production schema management.

## Part 5: Set environment variables in Windows
We need to provide the actual values to Spring Boot.

#### Option A: PowerShell
Open PowerShell in your backend directory.

Execute:
```
$env:DB_URL="jdbc:postgresql://localhost:5432/ai_skill_db"

$env:DB_USERNAME="postgres"

$env:DB_PASSWORD="your_actual_password"
```

Replace `your_actual_password` with your local PostgreSQL password.

Now run:
```
.\mvnw.cmd spring-boot:run
```

**Important:** These variables are available only in that PowerShell session and its child processes. If you use IntelliJ's Run button instead, configure the environment variables in the Run Configuration.

#### Option B: IntelliJ IDEA
1. Open Run → Edit Configurations.
2. Select your Spring Boot application.
3. Find Environment variables.
4. Add the three variables:
```
DB_URL=jdbc:postgresql://localhost:5432/ai_skill_db
DB_USERNAME=postgres
DB_PASSWORD=your_actual_password
```

5. Click Apply → OK.
6. Run your application.

Never commit actual passwords or credentials to GitHub.

## Part 6: Verify the database connection
Now start your Spring Boot application.

If the connection succeeds, you should see startup logs similar to:
```
HikariPool-1 - Starting...
HikariPool-1 - Start completed.
```
Started BackendApplication


Expected result

Your Spring Boot application has successfully established a database connection.

#### What is HikariCP?
You might notice `HikariPool` in the logs.

**HikariCP** is a database connection pool used by Spring Boot by default.

Instead of repeatedly creating new database connections, it manages and reuses connections efficiently.

For example:
```
Spring Boot
    |
    v
HikariCP Connection Pool
    |
    v
PostgreSQL
```

Don't worry about configuring HikariCP yet. We will use its default settings.

## Part 7: Common connection errors
You might encounter some errors during setup.

|Error	|Possible reason|
|-------|---------------|
|Connection refused|	PostgreSQL server is not running
Password authentication failed	Incorrect database password|
|Database does not exist|	Database name is incorrect|
|No suitable driver|	PostgreSQL dependency is missing|
|Could not resolve placeholder|	Environment variable is missing|

Remember: successful compilation does not necessarily mean a successful database connection. Check the startup logs.
