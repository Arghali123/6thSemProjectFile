
# **3. Lesson 2.15 — AI/ML Component Architecture**

## **3.1 What is AI/ML Component Architecture?**

AI/ML Component Architecture defines how Artificial Intelligence and Machine Learning components communicate with the rest of our application.

In our AI Skill & Career Management Platform, we want AI to perform three important tasks:

1. **Career Recommendations:** Recommend suitable career paths based on student interests, skills, and assessment results.
2. **Skill Gap Analysis:** Identify skills a student needs to develop for a particular career.
3. **Personalized Learning Roadmap:** Generate a learning roadmap based on the student's skill gaps and career goals.

We'll use the **Gemini model** for AI-powered analysis in our project.

## **3.2 How will AI integrate into our project?**

We have four major components:

| Component   | Responsibility                                                      |
| ----------- | ------------------------------------------------------------------- |
| React       | Collects user input and displays AI results                         |
| Spring Boot | Handles business logic and communicates with Gemini                 |
| PostgreSQL  | Stores student information, skills, assessments and recommendations |
| Gemini API  | Analyzes information and generates AI responses                     |

### **Architecture diagram**

<img src="./Phase2_Images/Phase2.15_Fig1.PNG" alt="Phase4.15 Fig1"/>

Notice something important:

**React does not communicate directly with Gemini or PostgreSQL.** Spring Boot manages these communications.

## **3.3 Understanding the AI Integration Flow**

Let's understand this using a real example.

Suppose a student wants to become a Java Backend Developer.

**Step 1 — React collects the request**

The student selects their career goal and clicks Generate Roadmap.

**Step 2 — React sends a request to Spring Boot**

```
POST /api/v1/ai/skill-gap-analysis
```

Request body:

```
{
  "careerGoal": "Java Backend Developer"
}
```

**Step 3 — Spring Boot retrieves student information**

Spring Boot retrieves relevant information from PostgreSQL:

```
{
  "currentSkills": [
    "Java",
    "OOP",
    "SQL"
  ],
  "careerGoal": "Java Backend Developer"
}
```

**Step 4 — Spring Boot communicates with Gemini**

Spring Boot sends a carefully structured prompt containing the student's relevant skills and career goal.

Example prompt:

```
You are a career guidance assistant.

Student skills:
- Java
- OOP
- SQL

Career goal:
Java Backend Developer

Identify the important missing skills
and suggest a learning roadmap.
```

**Step 5 — Gemini generates a response**

Gemini might identify skills such as:

- Spring Boot
- REST API Development
- Hibernate / JPA
- Git

**Step 6 — Spring Boot processes the response**

The backend validates and processes the AI response, then optionally saves the result in PostgreSQL.

**Step 7 — React displays the result**

The student sees the recommended skills and learning roadmap.

## **3.4 Important AI Architecture Components**

Let's identify the responsibilities of each component.

| Component      | Responsibility                             |
| -------------- | ------------------------------------------ |
| AI Controller  | Receives AI-related API requests           |
| AI Service     | Handles AI business logic                  |
| Prompt Builder | Prepares prompts using student information |
| Gemini Client  | Communicates with Gemini API               |
| Repository     | Retrieves and stores database information  |
| DTO            | Structures request and response data       |

These components will help us organize our Spring Boot application properly.

For example, our future backend structure could look like:

```
backend/
 └── src/main/java/com/project/
      ├── controller/
      │    └── AIController.java
      │
      ├── service/
      │    └── AIService.java
      │
      ├── ai/
      │    ├── GeminiClient.java
      │    └── PromptBuilder.java
      │
      ├── repository/
      │
      ├── entity/
      │
      └── dto/
```

This is a proposed structure, not code we need to implement yet.

## **3.5 Important Concept — Why use Spring Boot between React and Gemini?**

Consider two approaches:

**Approach A: React → Gemini API**

Not recommended

- Exposes the Gemini API key if handled in frontend code.
- Makes centralized business logic difficult.
- Makes access control harder.

  **Approach B: React → Spring Boot → Gemini API**

Recommended

- Keeps API credentials on the backend.
- Allows backend validation and authorization.
- Allows Spring Boot to retrieve student data.
- Provides centralized control over AI requests.

