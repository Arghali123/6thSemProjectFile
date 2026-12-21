# **Lesson 3.9 — Controller Layer & REST APIs**

## **1. What is the Controller Layer?**

The Controller Layer is responsible for receiving HTTP requests from clients and returning HTTP responses.

In our project, the client will be our React frontend.

For example, imagine a student opens our platform and clicks the **Register** button.

React sends registration information to Spring Boot.

The Controller receives that request and passes the information to the Service Layer.

**Simple definition:** The Controller Layer acts as the entry point of our backend API.

### **Controller responsibilities**

1. Receive HTTP requests.
2. Extract request data.
3. Call appropriate Service methods.
4. Return HTTP responses.
5. Set appropriate HTTP status codes.

**Important:** Controllers should not contain complex business logic or directly communicate with the database.

## **2. Understanding REST APIs**

REST stands for **Representational State Transfer**.

REST is an architectural style for designing network-based APIs.

A REST API allows applications to communicate through HTTP.

For our project:

- React is the frontend client.
- Spring Boot is the backend server.
- PostgreSQL is our database.
- REST APIs connect React and Spring Boot.

### **Example**

Suppose React wants to retrieve all users.

It sends:

```
GET /api/users
```

Spring Boot processes the request and returns JSON:

```
[
  {
    "userId": 1,
    "name": "Alex",
    "email": "alex@example.com"
  },
  {
    "userId": 2,
    "name": "Sam",
    "email": "sam@example.com"
  }
]
```

JSON is a lightweight data-interchange format commonly used by REST APIs.

## **3. Understanding HTTP Methods**

HTTP methods describe what operation a client wants the server to perform.

These are the most important methods for our project:

| HTTP Method | Purpose                   | Example            |
| ----------- | ------------------------- | ------------------ |
| GET         | Retrieve data             | Get all users      |
| POST        | Create data               | Register a user    |
| PUT         | Replace/update a resource | Update user        |
| PATCH       | Partially update data     | Update user's name |
| DELETE      | Delete data               | Delete a user      |

### **Remember this example**

Imagine our backend manages users.

| Operation      | HTTP Method | Endpoint       |
| -------------- | ----------- | -------------- |
| Get all users  | GET         | `/api/users`   |
| Get user by ID | GET         | `/api/users/1` |
| Register user  | POST        | `/api/users`   |
| Update user    | PUT         | `/api/users/1` |
| Delete user    | DELETE      | `/api/users/1` |

These are called API endpoints.

An endpoint combines an HTTP method with a URL path.

## **4. What is @RestController?**

Spring Boot provides the `@RestController` annotation.

It tells Spring that a class handles REST requests and that its handler methods return response data directly, typically serialized as JSON.

Example:

```
package com.aiskillplatform.controller;

import org.springframework.web.bind.annotation.RestController;

@RestController
public class UserController {

}
```

Let's understand:

- `@RestController` identifies the class as a REST controller.
- Spring detects the class through component scanning.
- Methods inside the class can handle HTTP requests using mapping annotations.

Technically, `@RestController` combines `@Controller` and `@ResponseBody`.

## **5. Understanding @RequestMapping**

We use `@RequestMapping` to define a base URL for a controller.

Example:

```
@RestController
@RequestMapping("/api/users")
public class UserController {

}
```

Now the controller's base path is:

```
/api/users
```

We can define different HTTP endpoints inside this controller.

For example:

```
@GetMapping
public String getUsers() {
    return "All users";
}
```

This handles:

```
GET /api/users
```

And:

```
@GetMapping("/{id}")
public String getUserById() {
    return "User details";
}
```

This handles:

```
GET /api/users/1
```

The `{id}` part is a path variable.

## **6. Important Controller Annotations**

Let's understand the annotations we'll use regularly.

| Annotation        | Purpose                             |
| ----------------- | ----------------------------------- |
| `@RestController` | Defines REST controller             |
| `@RequestMapping` | Defines base URL or request mapping |
| `@GetMapping`     | Handles GET requests                |
| `@PostMapping`    | Handles POST requests               |
| `@PutMapping`     | Handles PUT requests                |
| `@PatchMapping`   | Handles PATCH requests              |
| `@DeleteMapping`  | Handles DELETE requests             |
| `@PathVariable`   | Extracts values from URL paths      |
| `@RequestParam`   | Extracts URL query parameters       |
| `@RequestBody`    | Reads request body data             |
| `@ResponseStatus` | Sets a response status              |

We'll understand the three most important request-data annotations next.

## **7. Understanding @PathVariable**

Suppose React sends this request:

```
GET /api/users/15
```

We want to extract `15` from the URL.

We use `@PathVariable`.

```
@GetMapping("/{id}")
public String getUserById(@PathVariable Long id) {

    return "User ID: " + id;
}
```

When the request is:

```
GET /api/users/15
```

The `id` variable receives:

```
15
```

Another example:

```
GET /api/careers/5
```

```
@GetMapping("/careers/{careerId}")
public String getCareer(@PathVariable Long careerId) {

    return "Career ID: " + careerId;
}
```

**Remember:** `@PathVariable` extracts a value from the URL path.

## **8. Understanding @RequestParam**

Suppose we want to search for users by name.

React sends:

```
GET /api/users?name=Alex
```

Here, `name=Alex` is a query parameter.

We use `@RequestParam`.

```
@GetMapping("/search")
public String searchUsers(@RequestParam String name) {

    return "Searching for: " + name;
}
```

Request:

```
GET /api/users/search?name=Alex
```

Result:

```
Searching for: Alex
```

We can also define optional parameters:

```
@GetMapping("/search")
public String searchUsers(
        @RequestParam(required = false) String name) {

    return "Search: " + name;
}
```

### **PathVariable vs RequestParam**

| Feature  | PathVariable        | RequestParam                  |
| -------- | ------------------- | ----------------------------- |
| Location | URL path            | URL query string              |
| Example  | `/users/15`         | `/users?name=Alex`            |
| Purpose  | Identify a resource | Filter or customize a request |

This distinction is important when designing APIs.

## **9. Understanding @RequestBody**

This is one of the most important annotations for our registration API.

Suppose React sends registration information:

```
{
  "name": "Alex",
  "email": "alex@example.com"
}
```

The information is sent inside the HTTP request body.

We use `@RequestBody` to convert incoming JSON into a Java object.

Example:

```
@PostMapping
public String registerUser(@RequestBody User user) {

    return "User registered: " + user.getName();
}
```

Spring uses an HTTP message converter (typically Jackson) to deserialize the JSON into a Java object.

So the incoming JSON becomes a `User` object.

**Remember:**

- `@PathVariable` → URL path.
- `@RequestParam` → URL query parameter.
- `@RequestBody` → HTTP request body.

## **10. Understanding ResponseEntity**

So far, our examples return strings.

But real APIs should return appropriate HTTP status codes and response bodies.

For this, Spring provides `ResponseEntity`.

Example:

```
@GetMapping("/{id}")
public ResponseEntity<String> getUser() {

    return ResponseEntity.ok("User found");
}
```

This returns:

- HTTP status: `200 OK`
- Response body: `"User found"`

Another example:

```
@PostMapping
public ResponseEntity<String> createUser() {

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body("User created successfully");
}
```

This returns:

- HTTP status: `201 Created`
- Response body: `"User created successfully"`

### **Common HTTP status codes**

| Status | Meaning               | Typical use                               |
| ------ | --------------------- | ----------------------------------------- |
| 200    | OK                    | Successful GET or update                  |
| 201    | Created               | Resource successfully created             |
| 204    | No Content            | Successful deletion with no response body |
| 400    | Bad Request           | Invalid request                           |
| 401    | Unauthorized          | Authentication required or failed         |
| 403    | Forbidden             | User lacks permission                     |
| 404    | Not Found             | Resource doesn't exist                    |
| 409    | Conflict              | Duplicate or conflicting resource         |
| 500    | Internal Server Error | Unexpected server failure                 |

We will implement consistent error responses in our exception-handling lessons.

## **11. Connecting Controller → Service → Repository**

Now let's connect everything we've learned in Lessons 3.7, 3.8 and 3.9.

Our architecture:

**React Frontend**

Sends POST /api/users

**UserController**

Receives request and extracts JSON

**UserService**

Applies registration business rules

**UserRepository**

Saves the User entity

**PostgreSQL**

Persists user information

Let's implement this flow.

### **Step 1 — UserRepository**

We already created this in Lesson 3.7.

```
package com.aiskillplatform.repository;

import com.aiskillplatform.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository
        extends JpaRepository<User, Long> {

    boolean existsByEmail(String email);
}
```

### **Step 2 — UserService**

We created the foundation in Lesson 3.8.

```
package com.aiskillplatform.service;

import com.aiskillplatform.entity.User;
import com.aiskillplatform.repository.UserRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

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
}
```

### **Step 3 — UserController**

Now create:

`controller/UserController.java`

```
package com.aiskillplatform.controller;

import com.aiskillplatform.entity.User;
import com.aiskillplatform.service.UserService;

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

    @PostMapping
    public ResponseEntity<User> registerUser(
            @RequestBody User user) {

        User savedUser = userService.registerUser(user);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(savedUser);
    }
}
```

Let's understand what happens:

1. React sends a POST request to `/api/users`.
2. `@PostMapping` identifies the matching controller method.
3. `@RequestBody` converts JSON into a User object.
4. Controller calls `userService.registerUser(user)`.
5. Service checks whether the email already exists.
6. Repository saves the user.
7. Controller returns `201 Created` with the saved user.

Our first complete API flow!

One important note: this is a learning implementation. We will introduce DTOs in Lesson 3.10 so that we don't expose JPA entities directly through our API. We'll also improve exception handling and validation later.

## **12. Testing REST APIs**

We need a way to test our backend endpoints before connecting React.

Popular tools include:

**Postman**

Used to send HTTP requests and inspect API responses.


**Insomnia**

Another tool for testing and organizing API requests.



### **Test our registration API**

Start Spring Boot and send this request using Postman:

POST

`http://localhost:8080/api/users`

**Headers**

```
Content-Type: application/json
```

**Body → raw → JSON**

```
{
  "name": "Alex",
  "email": "alex@example.com"
}
```

**Expected result**

201 Created

```
{
  "userId": 1,
  "name": "Alex",
  "email": "alex@example.com"
}
```

Illustrative response. The generated ID and exact JSON depend on your entity and database state.

If you send the same email again, our service rejects the registration. Currently that exception is not yet translated into a proper HTTP error response; we'll solve that in Lesson 3.12.
