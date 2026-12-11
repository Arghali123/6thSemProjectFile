# **Lesson 2.14 — Designing API Architecture & Endpoint Structure**

## **1. What is API Architecture?**

API Architecture defines how different parts of our application communicate with each other through APIs.

In our project:

- React handles the frontend.
- Spring Boot handles backend operations and API endpoints.
- PostgreSQL stores application data.
- Python AI/ML handles intelligent recommendations and predictions.

For example, suppose a student wants to see recommended career paths.

The communication looks like this:

<img src="./Phase2_Images/Phase2.14_Fig1.PNG" alt="Phase2.14 Fig1"/>

## **2. What is an API Endpoint?**

An API endpoint is a specific URL through which the frontend communicates with the backend to perform an operation.

Example:

```
GET /api/careers
```

Here:

| Part       | Meaning     |
| ---------- | ----------- |
| GET        | HTTP method |
| `/api`     | API prefix  |
| `/careers` | Resource    |

Another example:

```
POST /api/assessments
```

This endpoint allows the frontend to submit an assessment.

## **3. Understanding HTTP Methods**

These are the main HTTP methods we'll use in our project.

| Method | Purpose                 | Example                    |
| ------ | ----------------------- | -------------------------- |
| GET    | Retrieve data           | Get all skills             |
| POST   | Create data             | Create assessment          |
| PUT    | Update entire resource  | Update user profile        |
| PATCH  | Update part of resource | Update phone number        |
| DELETE | Delete resource         | Delete a learning resource |

**Remember:** GET retrieves, POST creates, PUT/PATCH updates, and DELETE removes.

## **4. Designing Our Project API Endpoints**

Let's organize our APIs according to project modules.

### **A. Authentication APIs**

| Method | Endpoint             | Purpose       |
| ------ | -------------------- | ------------- |
| POST   | `/api/auth/register` | Register user |
| POST   | `/api/auth/login`    | Login user    |
| POST   | `/api/auth/logout`   | Logout user   |

### **B. User APIs**

| Method | Endpoint        | Purpose            |
| ------ | --------------- | ------------------ |
| GET    | `/api/users/me` | Get logged-in user |
| PUT    | `/api/users/me` | Update profile     |
| DELETE | `/api/users/me` | Delete account     |

### **C. Skills APIs**

| Method | Endpoint           | Purpose            |
| ------ | ------------------ | ------------------ |
| GET    | `/api/skills`      | Get all skills     |
| GET    | `/api/skills/{id}` | Get specific skill |
| POST   | `/api/skills`      | Create skill       |
| PUT    | `/api/skills/{id}` | Update skill       |

### **D. Career APIs**

| Method | Endpoint                   | Purpose             |
| ------ | -------------------------- | ------------------- |
| GET    | `/api/careers`             | Get all careers     |
| GET    | `/api/careers/{id}`        | Get specific career |
| GET    | `/api/careers/{id}/skills` | Get required skills |

### **E. Assessment APIs**

| Method | Endpoint                       | Purpose           |
| ------ | ------------------------------ | ----------------- |
| GET    | `/api/assessments`             | Get assessments   |
| POST   | `/api/assessments`             | Create assessment |
| POST   | `/api/assessments/{id}/submit` | Submit answers    |
| GET    | `/api/assessment-results/me`   | Get my results    |

### **F. AI Recommendation APIs**

| Method | Endpoint                         | Purpose                         |
| ------ | -------------------------------- | ------------------------------- |
| POST   | `/api/ai/career-recommendations` | Generate career recommendations |
| POST   | `/api/ai/skill-gap-analysis`     | Analyze missing skills          |
| GET    | `/api/ai/roadmaps/me`            | Get my learning roadmap         |

These are our proposed endpoint designs, not implemented APIs yet.

## **5. What is API Versioning?**

Suppose we initially create:

```
/api/careers
```

After some time, we change the response structure significantly.

Existing frontend applications might stop working.

To manage this, we can use API versioning:

```
/api/v1/careers
/api/v2/careers
```

- `v1` represents the first API version.
- `v2` represents the second API version.

For our project, we can start with **v1**.

## **6. What is a JSON Request and Response?**

React and Spring Boot will exchange data using JSON.

Example: React sends a registration request.

**Request:**

```
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "password": "example-password"
}
```

Spring Boot processes the request and returns:

**Response:**

```
{
  "message": "Registration successful",
  "userId": 101,
  "email": "rahul@example.com"
}
```

Notice that the response does not return the password.

## **7. Important concepts to remember**

By the end of this lesson, you should understand:

- API Architecture
- API Endpoints
- HTTP Methods
- REST API Naming Conventions
- API Versioning
- JSON Request and Response
- Organizing APIs into project modules
