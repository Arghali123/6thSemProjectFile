# **Lesson 3.12 — Global Exception Handling**

**Today's goal:** Learn how to handle application errors centrally in Spring Boot and return consistent error responses to React.

By the end of this lesson, you'll understand:

1. What exceptions are.
2. Why global exception handling is important.
3. What `@ControllerAdvice` does.
4. How `@ExceptionHandler` works.
5. How to create a custom exception.
6. How to build a standard error response.

## **1. What is an Exception?**

An exception is an event that interrupts the normal execution of a program.

Imagine a user tries to register with an email that already exists.

Our service might contain:

```
if (userRepository.existsByEmail(requestDTO.getEmail())) {
    throw new IllegalArgumentException("Email already exists");
}
```

Here:

- We check whether the email already exists.
- If it does, we throw an exception.
- Normal execution of that method stops.
- The exception needs to be handled appropriately.

Other examples:

| Situation                | Possible exception              |
| ------------------------ | ------------------------------- |
| User does not exist      | UserNotFoundException           |
| Duplicate email          | EmailAlreadyExistsException     |
| Invalid request data     | MethodArgumentNotValidException |
| Database operation fails | DataAccessException             |

## **2. What is the problem without Global Exception Handling?**

Suppose we have five controllers:

- UserController
- SkillController
- CareerController
- UserSkillController
- RecommendationController

If each controller handles exceptions independently, we may end up writing similar error-handling code repeatedly.

This causes:

- Duplicate code.
- Inconsistent error messages.
- Difficult maintenance.
- Controllers becoming unnecessarily complicated.

We need a central solution.

## **3. What is Global Exception Handling?**

Global Exception Handling means handling exceptions from different controllers in one centralized location.

Spring Boot provides two important annotations:

| Annotation          | Responsibility                                                  |
| ------------------- | --------------------------------------------------------------- |
| `@ControllerAdvice` | Makes a class available to handle exceptions across controllers |
| `@ExceptionHandler` | Defines which exception a particular handler method handles     |

Think of it this way:

- `@ControllerAdvice` = Central error-handling office.
- `@ExceptionHandler` = Rule specifying which error that office handles.

## **4. Create a Custom Exception**

Instead of throwing generic exceptions everywhere, we can create exceptions that describe our application's specific problems.

Let's create:

**File:** `exception/EmailAlreadyExistsException.java`

```
package com.aiskillplatform.exception;

public class EmailAlreadyExistsException
        extends RuntimeException {

    public EmailAlreadyExistsException(String message) {
        super(message);
    }
}
```

Explanation:

- `RuntimeException` is a Java unchecked exception.
- Our custom exception inherits its behavior.
- The constructor passes the message to the parent class.

Now update our UserService:

```
if (userRepository.existsByEmail(requestDTO.getEmail())) {
    throw new EmailAlreadyExistsException(
        "Email already exists"
    );
}
```

Our service now communicates the exact business problem.

## **5. Create a Global Exception Handler**

Create this file:

**File:** `exception/GlobalExceptionHandler.java`

```
package com.aiskillplatform.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmailAlreadyExistsException.class)
    public ResponseEntity<String> handleEmailAlreadyExists(
            EmailAlreadyExistsException ex) {

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneralException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("An unexpected error occurred");
    }
}
```

Let's understand it.

### `@RestControllerAdvice`

This tells Spring that the class provides centralized handling for REST controller exceptions.

It combines the behavior of:

- `@ControllerAdvice`
- `@ResponseBody`

### `@ExceptionHandler`

Example:

```
@ExceptionHandler(EmailAlreadyExistsException.class)
```

This method handles exceptions of type `EmailAlreadyExistsException`.

### `ResponseEntity`

We use `ResponseEntity` to control:

- HTTP status code.
- Response body.
- HTTP headers, when needed.

For a duplicate email, we return:

**HTTP Response**

409 Conflict

```
"Email already exists"
```

For an unexpected exception:

**HTTP Response**

500 Internal Server Error

```
"An unexpected error occurred"
```

**Important security practice:** Never expose internal exception messages, stack traces, database details, or secrets to the frontend. Log technical details securely on the backend instead.

## **6. Create a Standard Error Response DTO**

Returning plain strings is possible, but a structured JSON response is better for our React frontend.

Let's create:

**File:** `dto/response/ErrorResponseDTO.java`

```
package com.aiskillplatform.dto.response;

import java.time.LocalDateTime;

public class ErrorResponseDTO {

    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String message;
    private String path;

    // Getters and setters
}
```

Why these fields?

| Field     | Purpose                  |
| --------- | ------------------------ |
| timestamp | When the error occurred  |
| status    | HTTP status code         |
| error     | Short error category     |
| message   | Human-readable message   |
| path      | API endpoint that failed |

Now update our global exception handler:

```
package com.aiskillplatform.exception;

import com.aiskillplatform.dto.response.ErrorResponseDTO;

import jakarta.servlet.http.HttpServletRequest;
import java.time.LocalDateTime;

import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmailAlreadyExistsException.class)
    public ResponseEntity<ErrorResponseDTO> handleEmailExists(
            EmailAlreadyExistsException ex,
            HttpServletRequest request) {

        ErrorResponseDTO error = new ErrorResponseDTO();

        error.setTimestamp(LocalDateTime.now());
        error.setStatus(409);
        error.setError("Conflict");
        error.setMessage(ex.getMessage());
        error.setPath(request.getRequestURI());

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponseDTO> handleGeneralException(
            Exception ex,
            HttpServletRequest request) {

        // Log the technical exception securely in production.

        ErrorResponseDTO error = new ErrorResponseDTO();

        error.setTimestamp(LocalDateTime.now());
        error.setStatus(500);
        error.setError("Internal Server Error");
        error.setMessage("An unexpected error occurred");
        error.setPath(request.getRequestURI());

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(error);
    }
}
```

Example JSON response:

```
{
  "timestamp": "2026-12-18T14:30:00",
  "status": 409,
  "error": "Conflict",
  "message": "Email already exists",
  "path": "/api/users/register"
}
```

This gives React a predictable structure to work with.

## **7. How does the complete exception flow work?**

**1 React Frontend**

Sends registration request

**2 UserController**

Receives request

**3 UserService**

Checks business rules

**4 Custom Exception**

EmailAlreadyExistsException is thrown

**5 GlobalExceptionHandler**

@RestControllerAdvice catches the exception

**6 Structured JSON Error Response**

HTTP 409 Conflict returned to React


### Notice something important:
The controller does not need to write a try-catch block for every service method.

The global exception handler handles matching exceptions centrally.

## **8. Where should we place exception classes?**

Our backend structure now becomes:

```
com.aiskillplatform/
│
├── controller/
│   └── UserController.java
│
├── service/
│   └── UserService.java
│
├── repository/
│   └── UserRepository.java
│
├── entity/
│   └── User.java
│
├── dto/
│   ├── request/
│   │   └── UserRegisterRequestDTO.java
│   │
│   └── response/
│       ├── UserResponseDTO.java
│       └── ErrorResponseDTO.java
│
├── exception/
│   ├── EmailAlreadyExistsException.java
│   └── GlobalExceptionHandler.java
│
└── BackendApplication.java
```

This keeps exception handling separate from business logic.

## **9. Important concepts to remember**

| Concept                 | Remember this                                           |
| ----------------------- | ------------------------------------------------------- |
| Exception               | An event that interrupts normal program execution       |
| Custom Exception        | An exception created for a specific application problem |
| `@ControllerAdvice`     | Centralizes controller-related exception handling       |
| `@RestControllerAdvice` | Global exception handling with response bodies          |
| `@ExceptionHandler`     | Handles a particular exception type                     |
| `ResponseEntity`        | Controls HTTP response and status                       |
| ErrorResponseDTO        | Defines a consistent error response                     |

**One important distinction:** Validation failures are also exceptions. In our next lesson, we can use the global handler to handle validation errors and return field-specific messages.
