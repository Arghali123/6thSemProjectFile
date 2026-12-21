## **Lesson 3.11 — Validation**

**Today's goal:** Learn how to validate incoming API data before allowing it into our application's business logic or database.

By the end, you'll understand how to:

1. Validate incoming request DTOs.
2. Use Jakarta Bean Validation annotations.
3. Trigger validation using `@Valid`.
4. Understand common validation errors.
5. Apply validation to our User Registration API.

## **1. What is Validation?**

Validation means **checking whether the data received by our application is correct and acceptable before processing it.**

Imagine a user registering on our AI Skill & Career Management Platform.

They enter:

```
{
  "name": "",
  "email": "not-an-email",
  "password": "123"
}
```

This request has three problems:

- `name` is empty.
- `email` is not a valid email address.
- `password` is too short.

Without validation, invalid data might reach our service layer and database.

With validation, Spring Boot can reject the request and return an HTTP `400 Bad Request` response.

**Important:** Validation checks the incoming data. It does not replace business rules, authorization, or database constraints.

## **2. Jakarta Bean Validation**

Spring Boot supports Jakarta Bean Validation, which lets us add annotations to DTO fields.

The main annotations we'll use are:

| Annotation  | Purpose                                            |
| ----------- | -------------------------------------------------- |
| `@NotNull`  | Value must not be null                             |
| `@NotBlank` | String must not be null, empty, or whitespace-only |
| `@NotEmpty` | String or collection must not be null or empty     |
| `@Email`    | String must have a valid email format              |
| `@Size`     | Sets minimum and maximum size                      |
| `@Min`      | Number must be at least a given value              |
| `@Max`      | Number must not exceed a given value               |
| `@Pattern`  | Value must match a regular expression              |

### **Important differences**

- `@NotNull` checks only that a value isn't null.
- `@NotEmpty` also rejects empty strings or collections.
- `@NotBlank` rejects strings containing only whitespace.

For names, `@NotBlank` is generally a better choice than `@NotNull`.

## **3. Adding validation to our Request DTO**

Let's update the DTO we created in Lesson 3.10.

**File:** `dto/request/UserRegisterRequestDTO.java`

```
package com.aiskillplatform.dto.request;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class UserRegisterRequestDTO {

    @NotBlank(message = "Name is required")
    @Size(max = 100, message = "Name cannot exceed 100 characters")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Please provide a valid email")
    private String email;

    @NotBlank(message = "Password is required")
    @Size(min = 8, max = 100,
          message = "Password must be between 8 and 100 characters")
    private String password;

    // Getters and setters
}
```

Let's understand the annotations:

**Name**

```
@NotBlank(message = "Name is required")
@Size(max = 100)
```

The name cannot be blank and cannot exceed 100 characters.

**Email**

```
@NotBlank
@Email
```

The email must be provided and must have a valid email format.

**Password**

```
@NotBlank
@Size(min = 8, max = 100)
```

The password must be provided and meet the configured length requirement.

These are example registration rules. We can refine them as the project's requirements develop.

## **4. What is&#x20;**`@Valid`**?**

Adding validation annotations to a DTO is not enough.

We also need to tell Spring to validate the incoming request.

We do that using `@Valid` in the controller.

**File:** `controller/UserController.java`

```
package com.aiskillplatform.controller;

import com.aiskillplatform.dto.request.UserRegisterRequestDTO;
import com.aiskillplatform.dto.response.UserResponseDTO;
import com.aiskillplatform.service.UserService;

import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping("/register")
    public ResponseEntity<UserResponseDTO> registerUser(
            @Valid @RequestBody UserRegisterRequestDTO requestDTO) {

        UserResponseDTO response =
                userService.registerUser(requestDTO);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }
}
```

The important part is:

```
@Valid @RequestBody UserRegisterRequestDTO requestDTO
```

- `@RequestBody` converts the incoming JSON into a Java DTO.
- `@Valid` asks Spring to validate the DTO fields.
- If validation fails, Spring stops normal controller processing and returns a `400 Bad Request` response.

## **5. How validation works in our architecture**

```mermaid
flowchart TD
    A["<b>React Frontend</b><br/>User submits registration form"]
    B["<b>Controller</b><br/>Receives JSON and converts it into DTO"]
    C["<b>Validation ( @Valid )</b><br/>Checks DTO constraints"]
    D["❌<br/><b>Invalid</b><br/>400 Bad Request<br/>Service is not called"]
    E["✅<br/><b>Valid</b><br/>Continue to service<br/>Business logic runs"]
    F["<b>Repository → PostgreSQL</b><br/>Data is persisted if business rules also pass"]

    A --> B --> C
    C --> D
    C --> E
    E --> F

    classDef blue fill:#e8eefb,stroke:#e8eefb,color:#111,stroke-width:1px;
    classDef check fill:#ffffff,stroke:#22a559,color:#111,stroke-width:1.5px;
    classDef bad fill:#f8e4e4,stroke:#f8e4e4,color:#111;
    classDef good fill:#e2f1e7,stroke:#e2f1e7,color:#111;

    class A,B,F blue;
    class C check;
    class D bad;
    class E good;
```

Notice that validation happens before our service method runs.

## **6. What happens when validation fails?**

For example, React sends:

```
{
  "name": "Alex",
  "email": "invalid-email",
  "password": "123"
}
```

Spring detects invalid fields and returns a `400 Bad Request`.

The response may contain validation details, such as which fields failed and their messages. The exact default response structure can vary by Spring Boot version and configuration.

In our next lesson, **3.12 — Global Exception Handling**, we'll learn how to return consistent, readable error responses instead of relying on the default error format.

## **7. Do we need validation in React too?**

Yes!

We should validate in both places:

| React validation         | Backend validation                          |
| ------------------------ | ------------------------------------------- |
| Gives immediate feedback | Enforces rules on the server                |
| Improves user experience | Protects the API from invalid requests      |
| Can be bypassed          | Cannot be bypassed by skipping the frontend |

**Golden rule:** Frontend validation improves usability; backend validation enforces correctness.

## **8. Does validation require a dependency?**

If you included the Validation dependency during Spring Initializr setup, you should already have it.

Otherwise, add this Maven dependency:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

This brings in the Jakarta validation support used by our annotations.
