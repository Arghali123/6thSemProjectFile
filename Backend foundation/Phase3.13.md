# **Lesson 3.13 — Standard API Response Structure**

**Today's goal:** Design a consistent response format for every API endpoint in our AI Skill & Career Management Platform.

By the end, you'll understand:

1. Why APIs need a standard response structure.
2. How to create a generic `ApiResponseDTO`.
3. How Java Generics (`T`) work.
4. How to return consistent success responses.
5. How to integrate standard responses with global exception handling.
6. How React can consume these responses consistently.

## **1. The problem: Inconsistent API responses**

Imagine our application has three API endpoints.

**API 1 — Register User**

```
{
  "userId": 101,
  "name": "Alex",
  "email": "alex@example.com"
}
```

**API 2 — Get Skills**

```
[
  {
    "skillId": 1,
    "name": "Java"
  },
  {
    "skillId": 2,
    "name": "React"
  }
]
```

**API 3 — Register with an existing email**

```
{
  "status": 409,
  "message": "Email already exists"
}
```

Notice the problem?

Every API returns data in a different structure.

This makes frontend development more complicated because React must handle different response formats for different endpoints.

### **Our solution**

We will create one standard response format.

For example:

```
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": 101,
    "name": "Alex",
    "email": "alex@example.com"
  }
}
```

Now every API can follow the same structure.

## **2. What is a Standard API Response?**

A Standard API Response is a predefined JSON structure used consistently across API endpoints.

For our project, we will use three main fields:

| Field     | Purpose                                  |
| --------- | ---------------------------------------- |
| `success` | Indicates whether the request succeeded  |
| `message` | Provides a human-readable message        |
| `data`    | Contains the actual response information |

For errors, we can additionally include structured error details when needed.

**Important:** The standard response structure does not replace HTTP status codes. We still return appropriate HTTP statuses such as 200, 201, 400, 404 and 500.

## **3. Understanding Java Generics (**`T`**)**

Before creating our response DTO, we need to understand one important Java concept.

Consider these two methods:

```
public UserResponseDTO getUser() {
    // return user
}
```

```
public SkillResponseDTO getSkill() {
    // return skill
}
```

Both methods return different types.

What if we want one response class that can hold either type?

This is where Java Generics help.

A generic class can work with different data types without creating a separate class for each type.

Example:

```
public class Box<T> {

    private T value;

    public T getValue() {
        return value;
    }

    public void setValue(T value) {
        this.value = value;
    }
}
```

Here, `T` is a type parameter.

We can use it like this:

```
Box<String> stringBox = new Box<>();
Box<Integer> integerBox = new Box<>();
```

The same class works with different data types.

For our API:

- `ApiResponseDTO<UserResponseDTO>` can hold user data.
- `ApiResponseDTO<SkillResponseDTO>` can hold skill data.
- `ApiResponseDTO<List<SkillResponseDTO>>` can hold a list of skills.

This is why Generics are useful.

## **4. Create ApiResponseDTO**

Let's create our standard response class.

**File:** `dto/response/ApiResponseDTO.java`

```
package com.aiskillplatform.dto.response;

public class ApiResponseDTO<T> {

    private boolean success;
    private String message;
    private T data;

    public ApiResponseDTO(
            boolean success,
            String message,
            T data) {

        this.success = success;
        this.message = message;
        this.data = data;
    }

    // Getters and setters
}
```

Let's understand:

- `ApiResponseDTO<T>` means this class accepts a generic data type.
- `success` indicates the result.
- `message` explains the result.
- `data` contains the actual information.

### **Why use&#x20;**`T`**&#x20;instead of UserResponseDTO?**

Because we want the same response class to support multiple entities and response types.

Without Generics, we might need separate classes:

```
UserApiResponseDTO
SkillApiResponseDTO
CareerApiResponseDTO
```

With Generics, we need only:

```
ApiResponseDTO<T>
```

Much cleaner!

## **5. Create a Success Response**

Now let's update our UserController.

Previously, we returned:

```
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(response);
```

Now we wrap the response inside `ApiResponseDTO`.

```
@PostMapping("/register")
public ResponseEntity<ApiResponseDTO<UserResponseDTO>>
        registerUser(
        @Valid @RequestBody UserRegisterRequestDTO requestDTO) {

    UserResponseDTO response =
            userService.registerUser(requestDTO);

    ApiResponseDTO<UserResponseDTO> apiResponse =
            new ApiResponseDTO<>(
                    true,
                    "User registered successfully",
                    response
            );

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(apiResponse);
}
```

### **What changed?**

Previously:

```
{
  "userId": 101,
  "name": "Alex",
  "email": "alex@example.com"
}
```

Now:

```
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": 101,
    "name": "Alex",
    "email": "alex@example.com"
  }
}
```

Our API now follows a consistent response structure.

## **6. Using ApiResponseDTO for different APIs**

The biggest advantage of Generics becomes clear here.

**Get User API**

```
@GetMapping("/{id}")
public ResponseEntity<ApiResponseDTO<UserResponseDTO>>
        getUser(@PathVariable Long id) {

    UserResponseDTO user = userService.getUserById(id);

    ApiResponseDTO<UserResponseDTO> response =
            new ApiResponseDTO<>(
                    true,
                    "User retrieved successfully",
                    user
            );

    return ResponseEntity.ok(response);
}
```

**Get Skills API**

```
@GetMapping("/skills")
public ResponseEntity<ApiResponseDTO<List<SkillResponseDTO>>>
        getSkills() {

    List<SkillResponseDTO> skills =
            skillService.getAllSkills();

    ApiResponseDTO<List<SkillResponseDTO>> response =
            new ApiResponseDTO<>(
                    true,
                    "Skills retrieved successfully",
                    skills
            );

    return ResponseEntity.ok(response);
}
```

Notice that we are using the same `ApiResponseDTO` for completely different response types.

## **7. Integrating with Global Exception Handling**

Remember Lesson 3.12?

We created:

- `GlobalExceptionHandler`
- `EmailAlreadyExistsException`
- `ErrorResponseDTO`

Now we should make error responses consistent with our success response structure.

We can use the same `ApiResponseDTO` for errors.

For example, update the duplicate-email handler:

```
@ExceptionHandler(EmailAlreadyExistsException.class)
public ResponseEntity<ApiResponseDTO<Void>>
        handleEmailExists(EmailAlreadyExistsException ex) {

    ApiResponseDTO<Void> response =
            new ApiResponseDTO<>(
                    false,
                    ex.getMessage(),
                    null
            );

    return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
}
```

Why `Void`?

Because this error response does not contain actual data.

Example JSON:

```
{
  "success": false,
  "message": "Email already exists",
  "data": null
}
```

We can similarly update other exception handlers.

**Important:** Validation errors can later use a structured `errors` field containing field-specific messages. We will refine this when building our API error conventions.

## **8. Our complete API response architecture**

<div style="max-width:700px; margin:auto; font-family:system-ui, sans-serif; color:#111; background:#fff; padding:6px;">



  <div style="background:#f3ecfb; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">React Frontend</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">"Sends HTTP request"</div>
  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>


  <div style="background:#f3ecfb; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">Controller</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">Receive request and calls service</div>
  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>

 
  <div style="background:#f3ecfb; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">Service->Repository->PostgresSQL</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">Business Logic and database operation</div>
  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>

  
  <div style="border-radius:12px; padding:16px; text-align:center;border:2px solid green">
    <div style="font-weight:700; font-size:18px;border-color:green;">ApiResponseDTO</div>

  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>


  <div style="background:#e3f4e8; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">Standard JSON Response</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">success + message + data</div>
  </div>

</div>
If an exception occurs, the GlobalExceptionHandler creates the corresponding standard error response instead.

## **9. How React benefits from this**

Suppose our backend returns:

```
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": 101,
    "name": "Alex",
    "email": "alex@example.com"
  }
}
```

React can access the response consistently:

```
const response = await fetch("/api/users/register", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify(formData)
});

const result = await response.json();

if (response.ok && result.success) {
    console.log(result.message);
    console.log(result.data);
} else {
    console.error(result.message);
}
```

Notice:

- `response.ok` checks the HTTP status.
- `result.success` checks our application-level success flag.
- `result.message` provides the message.
- `result.data` contains the actual data.

Both HTTP status and the JSON success flag are useful.

## **10. Recommended backend structure**

Our response DTO folder now looks like this:

```
dto/
│
├── request/
│   ├── UserRegisterRequestDTO.java
│   └── ...
│
└── response/
    ├── UserResponseDTO.java
    ├── ErrorResponseDTO.java
    ├── ApiResponseDTO.java
    └── ...
```

### **Concepts to remember**

| Concept               | Meaning                                   |
| --------------------- | ----------------------------------------- |
| Standard API Response | Consistent JSON response format           |
| `ApiResponseDTO<T>`   | Generic response wrapper                  |
| `T`                   | Type parameter representing response data |
| `Void`                | Used when no response data is needed      |
| `ResponseEntity`      | Controls HTTP status and body             |
| `success`             | Application-level success indicator       |
