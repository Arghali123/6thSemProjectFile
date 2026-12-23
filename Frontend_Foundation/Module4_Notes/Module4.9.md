# **Lesson 4.9 — API Service Layer**

## **1. What is an API Service Layer?**

An API Service Layer is a separate part of the frontend application responsible for communicating with backend APIs.

Instead of writing HTTP requests inside every React component, we create dedicated service files.

For example:

```plaintext
React Components
       |
       v
API Service Layer
       |
       v
Axios
       |
       v
Spring Boot REST APIs
       |
       v
PostgreSQL
```

The component focuses on displaying data, while the service handles communication with the backend.

### **Without an API Service Layer**

Imagine three components need student information.

Each component writes its own request:

```javascript
// Dashboard.jsx
axios.get("http://localhost:8080/api/students");

// Profile.jsx
axios.get("http://localhost:8080/api/students/1");

// StudentList.jsx
axios.get("http://localhost:8080/api/students");
```

Problems:

- Repeated URLs.
- Repeated Axios code.
- Difficult maintenance.
- Changes may need to be made in multiple components.

### **With an API Service Layer**

We centralize those requests:

```plaintext
Dashboard.jsx ──────┐
Profile.jsx ────────┼──> studentService.js
StudentList.jsx ────┘          |
                               v
                         Axios Requests
                               |
                               v
                         Spring Boot
```

Now components simply call service functions.

## **2. Create the folder structure**

Inside `src`, create a `services` folder.

Our frontend structure will now look like this:

```plaintext
src/
│
├── components/
│   ├── common/
│   ├── student/
│   └── admin/
│
├── layouts/
│
├── pages/
│   ├── public/
│   ├── student/
│   └── admin/
│
├── services/
│   ├── api.js
│   └── studentService.js
│
├── App.jsx
└── main.jsx
```

We'll use two important files:

| File                | Responsibility                 |
| ------------------- | ------------------------------ |
| `api.js`            | Central Axios configuration    |
| `studentService.js` | Student-specific API functions |

## **3. Create a centralized Axios instance**

First, create:

`src/services/api.js`

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:8080/api",
  headers: {
    "Content-Type": "application/json",
  },
});

export default api;
```

Let's understand this.

### **A.&#x20;**`axios.create()`

```javascript
const api = axios.create({...});
```

This creates a customized Axios instance.

Instead of configuring the backend URL repeatedly, we configure it once.

### **B.&#x20;**`baseURL`

```javascript
baseURL: "http://localhost:8080/api"
```

This is the common starting URL for our backend endpoints.

For example:

```javascript
api.get("/students");
```

Will request:

```plaintext
http://localhost:8080/api/students
```

And:

```javascript
api.get("/students/1");
```

Will request:

```plaintext
http://localhost:8080/api/students/1
```

### **C. Default headers**

```javascript
headers: {
  "Content-Type": "application/json",
}
```

This tells the backend that our request body is JSON when we send JSON data.

## **4. Create the Student Service**

Now create:

`src/services/studentService.js`

```javascript
import api from "./api";

// Get all students
export const getAllStudents = async () => {
  const response = await api.get("/students");
  return response.data;
};

// Get student by ID
export const getStudentById = async (id) => {
  const response = await api.get(`/students/${id}`);
  return response.data;
};

// Create student
export const createStudent = async (studentData) => {
  const response = await api.post("/students", studentData);
  return response.data;
};

// Update student
export const updateStudent = async (id, studentData) => {
  const response = await api.put(
    `/students/${id}`,
    studentData
  );

  return response.data;
};

// Delete student
export const deleteStudent = async (id) => {
  const response = await api.delete(`/students/${id}`);
  return response.data;
};
```

We have now created a dedicated service for student-related API operations.

### **Why use async/await?**

Consider:

```javascript
const response = await api.get("/students");
```

The HTTP request takes time.

`await` pauses the execution of this asynchronous function until the request settles.

Then we return:

```javascript
return response.data;
```

This allows the React component to receive the actual response data instead of the entire Axios response object.

## **5. Use the service inside a React component**

Now let's update our StudentDashboard.

Previously, we wrote Axios directly inside the component.

Now we'll import our service function.

**File:&#x20;**`src/pages/student/StudentDashboard.jsx`

```javascript
import { useEffect, useState } from "react";
import { getAllStudents } from "../../services/studentService";

function StudentDashboard() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    const fetchStudents = async () => {
      try {
        const data = await getAllStudents();
        setStudents(data);
      } catch (error) {
        console.error("Failed to fetch students:", error);
      }
    };

    fetchStudents();
  }, []);

  return (
    <div>
      <h1>Student Dashboard</h1>

      <h2>Students</h2>

      {students.map((student) => (
        <div key={student.id}>
          <h3>{student.name}</h3>
          <p>{student.email}</p>
        </div>
      ))}
    </div>
  );
}

export default StudentDashboard;
```

### **What changed?**

Previously, the component contained:

```javascript
axios.get("http://localhost:8080/api/students");
```

Now it contains:

```javascript
const data = await getAllStudents();
```

The component no longer needs to know:

- The backend URL.
- How Axios is configured.
- Which HTTP method is used.
- How the request is constructed.

It only needs to know which service function to call.

**This is separation of concerns.**

## **6. Use other service functions**

The same approach works for creating, updating, and deleting students.

For example, to create a student:

```javascript
import { createStudent } from "../../services/studentService";

const handleCreateStudent = async () => {
  try {
    const newStudent = {
      name: "Alex",
      email: "alex@example.com",
    };

    const result = await createStudent(newStudent);

    console.log("Student created:", result);
  } catch (error) {
    console.error("Student creation failed:", error);
  }
};
```

To retrieve a student by ID:

```javascript
import { getStudentById } from "../../services/studentService";

const student = await getStudentById(1);
```

To update a student:

```javascript
import { updateStudent } from "../../services/studentService";

await updateStudent(1, {
  name: "Alex Updated",
  email: "alex.updated@example.com",
});
```

To delete a student:

```javascript
import { deleteStudent } from "../../services/studentService";

await deleteStudent(1);
```

These functions should be called from appropriate event handlers or effects, not executed directly while rendering a component.

## **7. How our API Service Layer works**

Let's understand the complete architecture:
<img src="../Module4_Images/Module4.9_Fig1.PNG" alt="Module4.8 Fig1"/>


The responsibilities are now separated:

| Layer           | Responsibility                        |
| --------------- | ------------------------------------- |
| React component | UI and user interaction               |
| API service     | Specific backend operations           |
| Axios instance  | Shared HTTP configuration             |
| Spring Boot     | Business logic and backend processing |
| PostgreSQL      | Persistent data storage               |

## **8. Important: How this helps our future authentication**

Later, we'll implement JWT authentication.

After login, our frontend will need to send a JWT token with protected API requests.

Because we created a centralized Axios instance, we can configure an Axios request interceptor in `api.js` to attach the token to requests.

Conceptually:

```plaintext
React Component
      |
      v
Student Service
      |
      v
Axios Instance
      |
      v
Request Interceptor
      |
      | Authorization: Bearer <JWT>
      v
Spring Security
```

We'll implement this when we reach authentication integration. **Do not add token handling yet**; our authentication lessons will cover it properly.

## **9. Important considerations**

### **A. Service functions must match backend endpoints**

Our examples assume Spring Boot provides endpoints such as:

```plaintext
GET     /api/students
GET     /api/students/{id}
POST    /api/students
PUT     /api/students/{id}
DELETE  /api/students/{id}
```

If your actual controller uses different endpoints or DTO formats, update the service accordingly.

### **B. Handle errors in the component**

The service can allow Axios errors to propagate to the component:

```javascript
try {
  const data = await getAllStudents();
  setStudents(data);
} catch (error) {
  console.error(error);
}
```

We'll study structured application-wide error handling in Lesson 4.12.

### **C. Avoid duplicate Axios configurations**

Don't create a separate Axios instance in every service file.

Prefer one shared instance:

```plaintext
services/
├── api.js
├── studentService.js
├── authService.js
└── adminService.js
```

All these services can import the same `api.js`.

We'll add the other service files as their corresponding features are implemented.
