# **Lesson 4.8 — Axios: Communicating with Spring Boot**

## **1. What is Axios?**

**Axios** is a JavaScript HTTP client library used to send HTTP requests from frontend applications to backend servers.

For example, imagine a student opens the Student Dashboard.

React needs to request student information from Spring Boot:

```plaintext
React Frontend
      |
      | HTTP GET request
      v
Spring Boot Backend
      |
      v
PostgreSQL Database
      |
      v
Spring Boot Backend
      |
      | JSON response
      v
React Frontend
      |
      v
Display Student Information
```

Axios makes the HTTP communication between React and Spring Boot easier.

## **2. Why do we need Axios?**

Suppose our Spring Boot backend provides this endpoint:

```http
GET http://localhost:8080/api/students
```

It returns:

```json
[
  {
    "id": 1,
    "name": "Alex",
    "email": "alex@example.com"
  },
  {
    "id": 2,
    "name": "Sam",
    "email": "sam@example.com"
  }
]
```

Our React frontend needs to:

1. Send a request to the backend.
2. Receive the response.
3. Read the JSON data.
4. Display the students on the page.

Axios helps us perform these operations.

## **3. Install Axios**

Open the terminal in your React frontend project.

Run:

```bash
npm install axios
```

After installation, Axios becomes available in your project.

You can verify it in `package.json`:

```json
{
  "dependencies": {
    "axios": "^1.0.0"
  }
}
```

The version shown is illustrative; your installed version may be different.

## **4. Understand HTTP methods**

Before writing Axios code, understand the HTTP methods we'll use.

| Method | Purpose               | Example                |
| ------ | --------------------- | ---------------------- |
| GET    | Retrieve data         | Get all students       |
| POST   | Create data           | Register a student     |
| PUT    | Replace/update data   | Update student profile |
| PATCH  | Partially update data | Update student name    |
| DELETE | Delete data           | Delete a student       |

These methods correspond to the REST APIs we learned in Module 3.

For example:

```plaintext
GET     /api/students
POST    /api/students
GET     /api/students/1
PUT     /api/students/1
DELETE  /api/students/1
```

## **5. Your first Axios GET request**

Let's retrieve student information from Spring Boot.

First, create a simple page:

`src/pages/student/StudentDashboard.jsx`

We'll use a simple example endpoint for now. Adjust the URL and response fields to match the actual Spring Boot controller and DTO in your project.

### **Create the StudentDashboard page**

**File:&#x20;**`src/pages/student/StudentDashboard.jsx`

```javascript
import { useEffect, useState } from "react";
import axios from "axios";

function StudentDashboard() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    axios
      .get("http://localhost:8080/api/students")
      .then((response) => {
        setStudents(response.data);
      })
      .catch((error) => {
        console.error("Error fetching students:", error);
      });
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

### **Understand the important parts**

**A. Import Axios**

```javascript
import axios from "axios";
```

This allows us to use Axios methods such as `get()`, `post()`, `put()`, and `delete()`.

**B. Store the response**

```javascript
const [students, setStudents] = useState([]);
```

We use React state to store the student data received from Spring Boot.

**C. Send the GET request**

```javascript
axios.get("http://localhost:8080/api/students")
```

This sends an HTTP GET request to the Spring Boot backend.

**D. Read the response**

```javascript
.then((response) => {
  setStudents(response.data);
});
```

Axios provides the response in an object. The actual JSON response body is available through `response.data`.

For example:

```javascript
response.data
```

might contain:

```json
[
  {
    "id": 1,
    "name": "Alex",
    "email": "alex@example.com"
  }
]
```

**E. Why use&#x20;**`useEffect`**?**

```javascript
useEffect(() => {
  // API request
}, []);
```

The empty dependency array means this effect runs after the component first mounts. This is a common way to fetch initial data.

**F. Why use&#x20;**`key={student.id}`**?**

React uses keys to identify list items when rendering collections. A stable database ID is a good choice.

## **6. Axios methods for CRUD operations**

Axios supports all the HTTP methods we need for our project.

### **A. GET — Retrieve data**

```javascript
const response = await axios.get(
  "http://localhost:8080/api/students"
);

console.log(response.data);
```

### **B. POST — Create data**

For example, register a new student:

```javascript
const studentData = {
  name: "Alex",
  email: "alex@example.com"
};

const response = await axios.post(
  "http://localhost:8080/api/students",
  studentData
);

console.log(response.data);
```

The second argument is the request body sent to Spring Boot.

### **C. PUT — Update data**

```javascript
const updatedStudent = {
  name: "Alex Updated",
  email: "alex.updated@example.com"
};

const response = await axios.put(
  "http://localhost:8080/api/students/1",
  updatedStudent
);

console.log(response.data);
```

### **D. PATCH — Partially update data**

```javascript
const response = await axios.patch(
  "http://localhost:8080/api/students/1",
  {
    name: "Alex Updated"
  }
);

console.log(response.data);
```

### **E. DELETE — Delete data**

```javascript
const response = await axios.delete(
  "http://localhost:8080/api/students/1"
);

console.log(response.data);
```

These are example requests. They will work only if your Spring Boot backend provides matching endpoints and accepts the corresponding request formats.

## **7. How Axios communicates with Spring Boot**

Let's connect what we learned in Module 3 with our frontend.

Suppose Spring Boot has a controller:

```java
@RestController
@RequestMapping("/api/students")
public class StudentController {

    @GetMapping
    public List<StudentResponseDTO> getAllStudents() {
        return studentService.getAllStudents();
    }
}
```

When React executes:

```javascript
axios.get("http://localhost:8080/api/students");
```

The process is:

**React Component**

StudentDashboard.jsx

Axios GET request

**Spring Boot Controller**

StudentController

**Service Layer**

Business logic

**Repository → PostgreSQL**

Retrieve student records

JSON response travels back

**React displays the data**

Notice how Axios connects the frontend to the backend, while Spring Boot handles business logic and database operations.

## **8. Common problems when using Axios**

| Problem            | Possible reason                            |
| ------------------ | ------------------------------------------ |
| `Network Error`    | Backend isn't running or URL is incorrect  |
| `404 Not Found`    | Endpoint doesn't exist                     |
| `400 Bad Request`  | Request data is invalid                    |
| `401 Unauthorized` | Authentication is required                 |
| `403 Forbidden`    | User lacks permission                      |
| CORS error         | Backend doesn't permit the frontend origin |

Remember our Module 3 lesson on CORS. If React runs on `localhost:5173` and Spring Boot runs on `localhost:8080`, the backend must allow the frontend origin.

Also, a failed request is not necessarily an Axios bug. Check the browser's Network tab and Spring Boot console to identify the actual cause.

## **9. Test your implementation**

1. Start PostgreSQL if your backend requires it.
2. Start the Spring Boot application.
3. Confirm the student GET endpoint works.
4. Start React using `npm run dev`.
5. Open the Student Dashboard.
6. Check the browser console and Network tab.
7. Verify that the returned student information appears.



Important

&#x20;If your backend doesn't yet have `/api/students`, don't create a random endpoint just to match this example. Use an existing endpoint or implement the matching controller when we work on backend integration.



## **10. What we learned**

| Concept          | Purpose                                        |
| ---------------- | ---------------------------------------------- |
| Axios            | HTTP client for frontend-backend communication |
| `axios.get()`    | Retrieve backend data                          |
| `axios.post()`   | Send data to create a resource                 |
| `axios.put()`    | Update a resource                              |
| `axios.patch()`  | Partially update a resource                    |
| `axios.delete()` | Delete a resource                              |
| `response.data`  | Access the response body                       |
| `useEffect()`    | Fetch initial data when a component mounts     |
| `useState()`     | Store API response data                        |

**One important distinction:** In this lesson, we are calling Axios directly from a component. In Lesson 4.9, we'll create a centralized API Service Layer so we don't repeat API request logic throughout the application.
