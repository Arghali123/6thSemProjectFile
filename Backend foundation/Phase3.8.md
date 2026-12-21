# **Lesson 3.8 — Service Layer**

## **1. What is the Service Layer?**

The Service Layer is responsible for handling the **business logic** of our application.

Business logic means the rules and decisions that determine how our application should behave.

For example, in our AI Skill & Career Management Platform:

- A user should not register with an email that already exists.
- A user should be able to add skills to their profile.
- A career recommendation should consider the user's skills.
- A user should only update their own profile.
- An AI recommendation request should follow our application's rules.

These operations belong in the Service Layer.

**Simple definition:** The Service Layer acts as the brain of our backend, deciding what should happen before or after database operations.

## **2. Where does the Service Layer fit?**

Let's revisit our three-tier backend architecture.

**Controller Layer**

Receives HTTP requests

**Service Layer**

Business Logic

Processes application rules

**Repository Layer**

Performs database operations

**PostgreSQL Database**

Stores application data

The flow is:

1. Controller receives a request.
2. Controller calls a Service method.
3. Service applies business rules.
4. Service calls Repository methods when database access is needed.
5. Repository communicates with PostgreSQL.
6. The result returns through the Service and Controller.

**Important:** The Controller should not directly perform database operations. It should delegate application logic to the Service Layer.

## **3. Why do we need a Service Layer?**

Imagine putting all the logic inside a Controller.

For example, our registration controller might need to:

- Check whether the email already exists.
- Validate registration rules.
- Create a user entity.
- Save the user.
- Prepare the response.

If we put all of this inside the Controller, it becomes large and difficult to maintain.

Instead, we separate responsibilities.

| Layer      | Responsibility                                    |
| ---------- | ------------------------------------------------- |
| Controller | Receives and responds to HTTP requests            |
| Service    | Applies business rules and coordinates operations |
| Repository | Reads and writes database data                    |

### **Benefits of the Service Layer**

1. **Separation of concerns:** Each layer has a clear responsibility.
2. **Reusability:** Multiple controllers can use the same service methods.
3. **Maintainability:** Business logic stays organized.
4. **Testability:** We can test business rules independently.
5. **Transaction management:** We can control database transactions.

## **4. What is the @Service annotation?**

Spring Boot provides the `@Service` annotation to identify a class as a service component.

Example:

```
package com.aiskillplatform.service;

import org.springframework.stereotype.Service;

@Service
public class UserService {

    public String greetUser() {
        return "Welcome to AI Skill Platform!";
    }
}
```

Let's understand:

- `@Service` tells Spring that this class belongs to the service layer.
- Spring automatically detects it through component scanning.
- Spring creates and manages an instance of this class as a Spring bean.
- Other Spring-managed classes can inject and use it.

**Remember:** `@Service` is a specialized form of Spring's component stereotype. It makes the class eligible for component scanning; it does not automatically implement business logic.

## **5. Dependency Injection in the Service Layer**

This is an extremely important Spring Boot concept.

Our `UserService` needs to communicate with `UserRepository`.

But should we manually create the repository object using `new UserRepository()`?

No!

`UserRepository` is an interface, and Spring Data JPA provides its implementation at runtime.

Spring manages that repository bean and injects it into our service.

This process is called **Dependency Injection (DI)**.

### **Constructor Injection**

We will use constructor injection in our project.

```
package com.aiskillplatform.service;

import com.aiskillplatform.repository.UserRepository;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

Let's understand this step by step.

**Step 1 — Declare the dependency**

```
private final UserRepository userRepository;
```

Our service requires a UserRepository.

**Step 2 — Create a constructor**

```
public UserService(UserRepository userRepository) {
    this.userRepository = userRepository;
}
```

Spring supplies the repository bean through the constructor.

**Step 3 — Use the repository**

Now we can call methods such as:

```
userRepository.save(user);
userRepository.findById(1L);
userRepository.findAll();
```

We do not manually instantiate the repository.

### **Why constructor injection?**

- Makes dependencies explicit.
- Allows fields to be `final`.
- Makes unit testing easier.
- Avoids unnecessary field injection.

Spring automatically uses a class's constructor when it has only one constructor, so we don't need `@Autowired` here.

## **6. Implementing Business Logic**

Let's build a real example for our platform.

Imagine a new user wants to register.

Our business rule:

**A user cannot register with an email address that already exists.**

Let's implement this in `UserService`.

```
package com.aiskillplatform.service;

import com.aiskillplatform.entity.User;
import com.aiskillplatform.repository.UserRepository;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User registerUser(User user) {

        // Check whether email already exists
        if (userRepository.existsByEmail(user.getEmail())) {
            throw new IllegalArgumentException(
                "Email is already registered"
            );
        }

        // Save user if email is available
        return userRepository.save(user);
    }
}
```

### **Understanding the workflow**

1. **Receive user information**

   The service receives the user object.
2. **Check the email**

   `existsByEmail()` asks the repository whether the email already exists.
3. **Apply the business rule**

   If the email exists, the service rejects registration.
4. **Save the user**

   If the email is available, the service calls `save()`.
5. **Return the result**

   The saved User entity is returned to the caller.

Notice something important:

- `existsByEmail()` is a database lookup.
- Deciding whether registration should be rejected is business logic.
- Therefore, the decision belongs in `UserService`.

In a production system, we would also validate input, handle duplicate-registration race conditions with a database unique constraint, and return appropriate API errors. We'll cover validation and exception handling in later lessons.

## **7. Understanding CRUD Methods in the Service Layer**

Our Repository already provides CRUD operations.

But we should not expose repository operations directly to the Controller.

Instead, the Service Layer creates application-level methods.

Example:

```
package com.aiskillplatform.service;

import com.aiskillplatform.entity.User;
import com.aiskillplatform.repository.UserRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    // Create
    public User createUser(User user) {
        return userRepository.save(user);
    }

    // Read one
    public Optional<User> getUserById(Long id) {
        return userRepository.findById(id);
    }

    // Read all
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }

    // Update
    public User updateUser(Long id, User updatedUser) {

        User existingUser = userRepository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("User not found")
            );

        existingUser.setName(updatedUser.getName());
        existingUser.setEmail(updatedUser.getEmail());

        return userRepository.save(existingUser);
    }

    // Delete
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
}
```

This is a simplified teaching example. Later, we'll improve it with DTOs, validation, and custom exceptions.

### **Understanding the update operation**

Let's examine this part:

```
User existingUser = userRepository.findById(id)
    .orElseThrow(() ->
        new RuntimeException("User not found")
    );
```

What happens here?

1. Repository searches for a user using the supplied ID.
2. `findById()` returns an `Optional<User>`.
3. `orElseThrow()` returns the user if present.
4. Otherwise, it throws an exception.

Then:

```
existingUser.setName(updatedUser.getName());
```

We modify the existing entity.

Finally:

```
return userRepository.save(existingUser);
```

We save the updated entity.

**Important:** With JPA, an entity already managed within a transaction can be updated through dirty checking without an explicit `save()` call. We'll understand that further when we study transaction management.

## **8. What is @Transactional?**

This is another important concept in the Service Layer.

`@Transactional` tells Spring to execute a method within a database transaction.

A transaction is a group of database operations treated as one unit.

Consider a registration operation:

1. Create a user.
2. Create their initial profile.
3. Save both records.

What if the user gets saved, but the profile operation fails?

We may end up with incomplete data.

A transaction helps ensure that the operations succeed together or roll back together.

Example:

```
import org.springframework.transaction.annotation.Transactional;

@Transactional
public User registerUser(User user) {

    return userRepository.save(user);
}
```

If an applicable unchecked exception escapes the transactional method, Spring's default transaction rules roll back the transaction.

### **readOnly transactions**

For methods that only read data, we can use:

```
@Transactional(readOnly = true)
public List<User> getAllUsers() {
    return userRepository.findAll();
}
```

This indicates that the method is intended for reading.

It can help persistence providers optimize certain operations, but it is not a security guarantee that prevents all writes.

### **Important transaction annotations**

| Annotation                        | Purpose                                                      |
| --------------------------------- | ------------------------------------------------------------ |
| `@Transactional`                  | Runs operations within a transaction                         |
| `@Transactional(readOnly = true)` | Marks a transaction as read-only                             |
| `@Rollback`                       | Commonly used in Spring tests to roll back test transactions |

We'll explore transactions more deeply when we work with multiple database operations.

## **9. Should we create an Interface for every Service?**

You might see tutorials using this structure:

```
service/
├── UserService.java
└── impl/
    └── UserServiceImpl.java
```

In this approach:

- `UserService` is an interface.
- `UserServiceImpl` implements the interface.

This is a valid architecture, but it is not mandatory.

For our project, we'll initially use a straightforward service class:

```
service/
├── UserService.java
├── UserSkillService.java
├── SkillService.java
└── CareerService.java
```

Why?

- Less boilerplate for a beginner project.
- Easier to understand.
- Constructor injection still works.
- We can introduce interfaces when multiple implementations or a clear abstraction genuinely require them.

**Architecture principle:** Don't add complexity without a reason.

## **10. How our project will use the Service Layer**

Our AI Skill & Career Management Platform will eventually have services such as:

| Service                 | Responsibility                           |
| ----------------------- | ---------------------------------------- |
| `UserService`           | Registration and user profile operations |
| `UserSkillService`      | Managing user skills and proficiency     |
| `SkillService`          | Managing the skill catalogue             |
| `CareerService`         | Managing career information              |
| `RecommendationService` | Coordinating career recommendation logic |
| `GeminiService`         | Communicating with the Gemini API        |

For example, `RecommendationService` may:

1. Retrieve a user's skills through `UserSkillRepository`.
2. Retrieve career requirements through `CareerRepository`.
3. Prepare relevant context.
4. Call `GeminiService`.
5. Process the AI response.
6. Return a recommendation result.

This is why keeping business logic organized in the Service Layer is so important.

# **11. Lesson 3.8 — Practical Implementation**

Let's implement the foundation of our actual `UserService`.

**File location:**

```
backend/
└── src/
    └── main/
        └── java/
            └── com/
                └── aiskillplatform/
                    ├── entity/
                    │   └── User.java
                    ├── repository/
                    │   └── UserRepository.java
                    └── service/
                        └── UserService.java
```

Create `UserService.java`:

```
package com.aiskillplatform.service;

import com.aiskillplatform.entity.User;
import com.aiskillplatform.repository.UserRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Transactional
    public User registerUser(User user) {

        if (userRepository.existsByEmail(user.getEmail())) {
            throw new IllegalArgumentException(
                "Email already exists"
            );
        }

        return userRepository.save(user);
    }

    @Transactional(readOnly = true)
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
}
```

This gives us a starting point for our Service Layer.

Make sure your `User` entity has the `email` property and the corresponding getter, and that your `UserRepository` contains `existsByEmail(String email)`.
