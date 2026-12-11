## **2.17.1 What is a System Architecture Diagram?**

A System Architecture Diagram is a visual representation of the different components of an application and how they communicate with each other.

It helps us understand:

- Which technologies are used.
- What responsibilities each component has.
- How data moves between components.
- How frontend, backend, database, and AI communicate.

For our project, we'll combine everything we learned in Lessons 2.1–2.16.

## **2.17.2 Technologies used in our project**

| Layer           | Technology                  | Responsibility                        |
| --------------- | --------------------------- | ------------------------------------- |
| Frontend        | React                       | User interface                        |
| Backend         | Spring Boot                 | Business logic and REST APIs          |
| Database        | PostgreSQL                  | Store application data                |
| AI              | Gemini API                  | AI-powered recommendations            |
| Authentication  | Spring Security + JWT       | User authentication and authorization |
| ORM             | Spring Data JPA / Hibernate | Database operations                   |
| Version Control | Git + GitHub                | Source code management                |
| Deployment      | Docker + CI/CD              | Application deployment                |

## **2.17.3 Complete System Architecture**

First, let's understand the architecture at a high level.

## **AI Skill & Career Management Platform**

High-level architecture

<img src="./Phase2_Images/Phase2.17_Fig1.PNG" alt="Phase2.17 Fig1"/>

## **2.17.4 Detailed Backend Architecture**

Now let's look inside Spring Boot.

Spring Boot is not just one file. We divide it into different layers so our code remains organized and maintainable.

<img src="./Phase2_Images/Phase2.17_Fig2.PNG" alt="Phase2.17 Fig2"/>

We also have two important supporting components:

- **Security Layer:** Spring Security, JWT validation, authentication and authorization.
- **AI Integration Layer:** AIService, GeminiClient and PromptBuilder.

The AI integration layer is called by the service layer when AI functionality is required.

### **Proposed Spring Boot project structure**

```
backend/
└── src/main/java/com/project/
    │
    ├── config/
    │   └── SecurityConfig.java
    │
    ├── controller/
    │   ├── AuthController.java
    │   ├── UserController.java
    │   ├── SkillController.java
    │   ├── CareerController.java
    │   ├── AssessmentController.java
    │   └── AIController.java
    │
    ├── service/
    │   ├── UserService.java
    │   ├── CareerService.java
    │   ├── AssessmentService.java
    │   └── AIService.java
    │
    ├── repository/
    │
    ├── entity/
    │
    ├── dto/
    │
    ├── security/
    │
    └── ai/
        ├── GeminiClient.java
        └── PromptBuilder.java
```

This is our proposed structure. We'll implement it in the development phase.

## **2.17.5 Database Architecture**

Our PostgreSQL database will contain the following main tables:

| Table              | Purpose                        |
| ------------------ | ------------------------------ |
| users              | User information               |
| skills             | Available skills               |
| careers            | Available career paths         |
| assessments        | Assessment information         |
| assessment_results | Student assessment results     |
| learning_resources | Learning materials             |
| recommendations    | AI-generated recommendations   |
| user_skills        | Student skills and proficiency |
| career_skills      | Skills required for careers    |

Additional tables, such as assessment questions and answer options, can be included in the final schema if required.

The backend communicates with PostgreSQL using Spring Data JPA and Hibernate.

## **2.17.6 Complete AI Recommendation Data Flow**

Let's combine our previous lessons into one practical example.

Suppose a student wants to become a Java Backend Developer.

The complete flow:

1. Student logs into React.
2. React sends credentials to Spring Boot.
3. Spring Boot verifies credentials and authenticates the student.
4. React sends a career recommendation request.
5. Spring Boot validates the JWT and checks permissions.
6. Spring Boot retrieves student skills and assessment results from PostgreSQL.
7. Spring Boot prepares a prompt using the retrieved information.
8. Gemini analyzes the information and generates recommendations.
9. Spring Boot validates the AI response and optionally stores it in PostgreSQL.
10. Spring Boot sends a JSON response to React.
11. React displays career recommendations and the learning roadmap.

## **2.17.7 Final Architecture Diagram Using Mermaid**

This is an important diagram for your project documentation and presentation.

<img src="./Phase2_Images/Phase2.17_Fig3.PNG" alt="Phase2.17 Fig3"/>

**How to read this diagram:**

- The upper part represents users and the frontend.
- The middle part represents Spring Boot.
- The lower branches represent database and AI integration.
- Arrows represent communication and data flow.

## **2.17.8 Deployment Architecture — Where will everything run?**

Our application will eventually be deployed.

A possible deployment architecture:

| Component   | Deployment                              |
| ----------- | --------------------------------------- |
| React       | Frontend hosting service                |
| Spring Boot | Backend hosting service                 |
| PostgreSQL  | Managed PostgreSQL or Docker deployment |
| Gemini      | Google's hosted API                     |
| GitHub      | Source code and CI/CD workflows         |
| Docker      | Containerization                        |

We will use Docker and CI/CD to automate deployment.

The exact hosting provider will be decided during the deployment phase.
