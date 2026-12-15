
# 3. Lesson 3.1 — Spring Boot Project Setup

## Part 1: What are we building?
First, let's understand what Spring Boot will do in our project.

Our backend will act as the middle layer between React, PostgreSQL and Gemini AI.



## Part 2: Open Spring Initializr
Spring Initializr is an official tool that generates the initial Spring Boot project structure.


### Part 3: Select dependencies
Add these dependencies:

**Spring Web**

Build REST APIs and handle HTTP requests.


**Spring Data JPA**

Communicate with databases using JPA repositories.


**PostgreSQL Driver**

Connect Spring Boot with PostgreSQL.


**Validation**

Validate incoming user data.


**Spring Boot DevTools**

Convenient development-time restart support.


## Part 4: Generate and open the project
1. Click **Generate** on Spring Initializr.
2. Extract the downloaded ZIP file.
3. Open IntelliJ IDEA.
4. Select **Open** and choose the extracted backend folder.
5. Wait for Maven to download the dependencies.
6. Open the main application class.

It should look similar to this:
```
package com.aiskillplatform;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BackendApplication {

    public static void main(String[] args) {
        SpringApplication.run(BackendApplication.class, args);
    }

}
```

### Understanding the important parts:
- `@SpringBootApplication`: Marks the main Spring Boot application class and enables auto-configuration and component scanning.
- `main()`: Starting point of our Java application.
- `SpringApplication.run()`: Starts the Spring Boot application.

## Part 5: Run your application
In IntelliJ, open `BackendApplication.java.`

Click the green Run button beside the main() method.

Alternatively, using Windows CMD inside the backend project directory:
```
mvnw.cmd spring-boot:run
```

If everything works, you should see a message similar to:
```
Tomcat started on port 8080
Started BackendApplication
```

Expected result
Your Spring Boot application is now running on your local machine at:
```
http://localhost:8080
```
You may see a Whitelabel Error Page if you open this URL because we haven't created any API endpoints yet. That is normal!
