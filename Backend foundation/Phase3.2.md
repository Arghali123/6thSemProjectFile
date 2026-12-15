# **Lesson 3.2 — Backend Package & Folder Structure**

## **Part 1: Why do we need a package structure?**

Imagine putting all our backend code into one Java package.

For example:

```
com.aiskillplatform/
    User.java
    Skill.java
    Career.java
    UserController.java
    SkillController.java
    UserService.java
    UserRepository.java
    ...
```

As our project grows, managing hundreds of classes becomes difficult.

To solve this problem, we organize classes into different packages based on their responsibilities.

This is called **package organization**.

## **Part 2: Understanding our packages**

We will create eight main packages.

| Package      | Responsibility                              |
| ------------ | ------------------------------------------- |
| `controller` | Handles HTTP requests and responses         |
| `service`    | Contains business logic                     |
| `repository` | Communicates with the database              |
| `entity`     | Represents database tables                  |
| `dto`        | Transfers data between frontend and backend |
| `exception`  | Handles application errors                  |
| `config`     | Contains application configurations         |
| `security`   | Handles authentication and authorization    |

Let's understand each using our project.

### **1. Controller package**

The controller receives requests from React.

Example:

A student wants to view available careers.

React sends:

```
GET /api/careers
```

Our `CareerController.java` receives this request.

```
@RestController
@RequestMapping("/api/careers")
public class CareerController {

    @GetMapping
    public String getCareers() {
        return "List of available careers";
    }
}
```

**Responsibility:** Receive HTTP requests and return responses.

### **2. Service package**

The service layer contains our application's business logic.

For example:

- Calculate student skill scores.
- Process career recommendations.
- Identify skill gaps.
- Communicate with Gemini AI.

Example:

```
@Service
public class CareerService {

    public String getCareerRecommendations() {
        return "Recommended careers";
    }
}
```

**Responsibility:** Decide how the application should process information.

### **3. Repository package**

The repository layer communicates with PostgreSQL through Spring Data JPA.

Example:

```
@Repository
public interface CareerRepository
        extends JpaRepository<Career, Long> {

}
```

Here:

- `CareerRepository` manages career-related database operations.
- `JpaRepository` provides common database operations.
- `Career` represents our entity.
- `Long` represents the primary key's Java type.

**Responsibility:** Perform database operations.

### **4. Entity package**

Entities represent database tables.

For example, our `Career` entity represents the `careers` table.

```
@Entity
@Table(name = "careers")
public class Career {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long careerId;

    private String careerName;
}
```

**Responsibility:** Map Java classes to database tables.

### **5. DTO package**

DTO stands for Data Transfer Object.

Suppose our database contains:

```
user_id
user_name
email
password_hash
phone
```

But React only needs:

```
{
    "userName": "Ram",
    "email": "ram@example.com"
}
```

We use DTOs to control what information is transferred.

Example:

```
public class UserResponseDTO {

    private String userName;
    private String email;
}
```

**Responsibility:** Transfer only the required data between application layers and clients.

### **6. Exception package**

Suppose a student requests a career that doesn't exist.

Instead of returning an unclear error, we handle it properly.

Example:

```
public class CareerNotFoundException
        extends RuntimeException {

    public CareerNotFoundException(String message) {
        super(message);
    }
}
```

**Responsibility:** Handle application errors in a structured way.

### **7. Config package**

Contains application configuration classes.

Examples:

- CORS configuration.
- Bean configuration.
- Application-specific settings.

**Responsibility:** Configure how different parts of our application behave.

### **8. Security package**

Handles application security.

Examples:

- User authentication.
- Authorization.
- Password encoding.
- JWT security.

**Responsibility:** Protect our application and its resources.

## **Part 3: How do these packages communicate?**

Consider a student requesting career recommendations.

**React Frontend**

Requests career recommendations

**Controller**

Receives the API request

**Service**

Processes business logic and recommendation rules

**Repository**

Retrieves required data from PostgreSQL

**PostgreSQL**

Stores student, skill and career data

Data returns through the repository and service to the controller, which sends a response to React.

Gemini AI integration will be handled through the service layer, using a dedicated integration component when we implement it.

**Important rule:** Controllers should not directly communicate with repositories in our architecture. They should call services, and services should use repositories.

## **Part 4: Create our actual package structure**

Now let's implement this in IntelliJ IDEA.

Inside:

`src/main/java/com/aiskillplatform/`

Create these eight packages:

```
com.aiskillplatform
│
├── controller
├── service
├── repository
├── entity
├── dto
├── exception
├── config
└── security
```

### **IntelliJ steps**

1. Open `src/main/java`.
2. Right-click `com.aiskillplatform`.
3. Select New → Package.
4. Create each package listed above.
5. Keep `BackendApplication.java` directly inside `com.aiskillplatform`.


One important detail: Spring Boot automatically scans the main application package and its subpackages. That's why we keep all eight packages underneath `com.aiskillplatform`.
