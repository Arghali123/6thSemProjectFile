# Lesson 4.14 — Frontend Integration

## 1. Learning objectives
By the end of this lesson, you'll understand how to:
1. Connect React with Spring Boot.
2. Configure the frontend API base URL.
3. Organize frontend API services.
4. Connect React forms with backend endpoints.
5. Retrieve and display backend data.
6. Handle authentication-related responses.
7. Understand the complete frontend-to-backend request lifecycle.
8. Test the integration between React and Spring Boot.

## 2. Understanding our complete architecture
Until now, we've developed the frontend foundation separately.

Now let's understand how all our technologies communicate.

![Module4.14 Fig1](../Module4_Images/Module4.14_Fig1.svg)


Our main communication flow is:
```
React
  |
  | HTTP Request
  v
Spring Boot Controller
  |
  v
Service Layer
  |
  v
Repository
  |
  v
PostgreSQL
  |
  v
Response to React
```

The Gemini integration will also be accessed through appropriate Spring Boot backend services, rather than exposing its API credentials in React.

## 3. Configure the frontend environment
We should avoid hardcoding the backend URL in multiple files.

Vite supports environment variables.

Create this file inside the frontend root directory:

`.env`
```
VITE_API_BASE_URL=http://localhost:8080/api
```

Now update:

`src/services/api.js`
```
import axios from "axios";

const api = axios.create({

  baseURL: import.meta.env.VITE_API_BASE_URL,

  headers: {
    "Content-Type": "application/json"
  }

});

export default api;
```

**Why use environment variables?**

Suppose we deploy our project later.

Our backend URL may change:
|Environment	|Backend URL|
|---------------|-----------|
|Local development|`http://localhost:8080/api`|
|Production|	`https://api.example.com/api`|

We can configure different environment files without changing our service code.

For example:

`.env.production`
```
VITE_API_BASE_URL=https://api.example.com/api
```

**Important:** Variables prefixed with `VITE_` are exposed to frontend code. Never store database passwords, Gemini API keys, or other private secrets in them.

Restart the Vite development server after changing environment configuration.

## 4. Verify backend endpoints
Before connecting the frontend, we must know which endpoints our Spring Boot backend actually provides.

For this lesson, we'll use illustrative endpoints. Match them against your existing controllers and DTOs.

Example API contract:
|Method	 |Endpoint	|Purpose|
|--------|----------|-------|
|GET|	`/students`|	Retrieve all students|
|GET|	`/students/{id}`|	Retrieve one student|
|POST|	`/auth/register`|	Register user|
|POST|	`/auth/login`|	Authenticate user|
|GET|	`/users/profile`|Retrieve current profile|

The endpoints above assume that `/api` is already configured as the base URL.

For example:
```
Base URL:
http://localhost:8080/api

Endpoint:
/students

Complete URL:
http://localhost:8080/api/students
```

Don't assume an endpoint exists just because it appears in this example. Verify its controller mapping first.

## 5. Configure CORS in Spring Boot
CORS stands for **Cross-Origin Resource Sharing.**

Our React frontend and Spring Boot backend usually run on different origins during development.

For example:
```
React:
http://localhost:5173

Spring Boot:
http://localhost:8080
```

The browser may block cross-origin requests unless the backend allows them.

We previously studied CORS in Module 3, Lesson 3.14. Let's revise how it affects integration.

A Spring Boot configuration can look like this:
```
@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {

        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(
                CorsRegistry registry
            ) {

                registry.addMapping("/api/**")
                    .allowedOrigins("http://localhost:5173")
                    .allowedMethods(
                        "GET",
                        "POST",
                        "PUT",
                        "PATCH",
                        "DELETE",
                        "OPTIONS"
                    )
                    .allowedHeaders("*");

            }
        };
    }
}
```

**Important for our project**: Since we use Spring Security, CORS must also be configured appropriately in the Spring Security filter chain. A standalone MVC configuration might not be sufficient.

Do not allow every origin in production. Configure the actual deployed frontend origin.

## 6. Connect React with our existing student API
We already created:

`src/services/studentService.js`


Let's use it to retrieve student data.
```
import api from "./api";

export const getAllStudents = async () => {

  const response = await api.get("/students");

  return response.data;

};

export const getStudentById = async (id) => {

  const response = await api.get(`/students/${id}`);

  return response.data;

};

export const createStudent = async (studentData) => {

  const response = await api.post(
    "/students",
    studentData
  );

  return response.data;

};

export const updateStudent = async (id, studentData) => {

  const response = await api.put(
    `/students/${id}`,
    studentData
  );

  return response.data;

};

export const deleteStudent = async (id) => {

  const response = await api.delete(`/students/${id}`);

  return response.data;

};
```

Notice that we import the shared Axios instance:
```
import api from "./api";
```

We don't need to repeat the base URL in every request.

**How the request travels**
```
StudentDashboard.jsx
       |
       v
getAllStudents()
       |
       v
studentService.js
       |
       v
api.get("/students")
       |
       v
Spring Boot Controller
       |
       v
Service → Repository
       |
       v
PostgreSQL
```

## 7. Display backend data in React
Now let's connect our dashboard to the API.

File:

`src/pages/student/StudentDashboard.jsx`
```
import { useEffect, useState } from "react";

import { getAllStudents } from "../../services/studentService";

import Loading from "../../components/common/Loading";

import { getErrorMessage } from "../../utils/errorHandler";

function StudentDashboard() {

  const [students, setStudents] = useState([]);

  const [loading, setLoading] = useState(true);

  const [error, setError] = useState("");

  useEffect(() => {

    const fetchStudents = async () => {

      try {

        const data = await getAllStudents();

        setStudents(data);

      } catch (err) {

        setError(getErrorMessage(err));

      } finally {

        setLoading(false);

      }

    };

    fetchStudents();

  }, []);

  if (loading) {
    return <Loading message="Loading students..." />;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <div>

      <h1>Student Dashboard</h1>

      {students.length === 0 ? (

        <p>No students found.</p>

      ) : (

        students.map((student) => (

          <div key={student.id}>

            <h3>{student.name}</h3>

            <p>{student.email}</p>

          </div>

        ))

      )}

    </div>
  );
}

export default StudentDashboard;
```

**Understand the complete integration**

1. React renders StudentDashboard.
2. `useEffect` executes after the component mounts.
3. `getAllStudents()` calls our API service.
4. Axios sends the HTTP request.
5. Spring Boot processes the request.
6. PostgreSQL provides the requested data through the repository.
7. Spring Boot returns a response.
8. React stores the response using `setStudents()`.
9. React renders the student information.
This is the core frontend-backend integration pattern.

## 8. Connect registration and login forms
We already created Login and Register forms in Lesson 4.10.

Now let's understand how they communicate with Spring Boot.

Create:

`src/services/authService.js`
```
import api from "./api";

export const registerUser = async (userData) => {

  const response = await api.post(
    "/auth/register",
    userData
  );

  return response.data;

};

export const loginUser = async (credentials) => {

  const response = await api.post(
    "/auth/login",
    credentials
  );

  return response.data;

};
```

These are illustrative endpoint paths. Use the actual endpoint mappings and request DTO fields from your existing Spring Boot authentication controllers.

**Registration form integration**

Inside your Register component, the submission handler can call the service:
```
import { useState } from "react";

import { registerUser } from "../../services/authService";

import { getErrorMessage } from "../../utils/errorHandler";

function Register() {

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  const [error, setError] = useState("");

  const [success, setSuccess] = useState("");

  const [loading, setLoading] = useState(false);

  const handleChange = (e) => {

    const { name, value } = e.target;

    setFormData({
      ...formData,
      [name]: value
    });

  };

  const handleSubmit = async (e) => {

    e.preventDefault();

    setError("");
    setSuccess("");

    if (
      !formData.name.trim() ||
      !formData.email.trim() ||
      !formData.password
    ) {
      setError("Please fill in all fields.");
      return;
    }

    try {

      setLoading(true);

      await registerUser(formData);

      setSuccess("Registration successful!");

    } catch (err) {

      setError(getErrorMessage(err));

    } finally {

      setLoading(false);

    }

  };

  return (
    <div>

      <h1>Register</h1>

      {error && <p>{error}</p>}

      {success && <p>{success}</p>}

      <form onSubmit={handleSubmit}>

        <input
          name="name"
          placeholder="Full name"
          value={formData.name}
          onChange={handleChange}
        />

        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formData.email}
          onChange={handleChange}
        />

        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formData.password}
          onChange={handleChange}
        />

        <button type="submit" disabled={loading}>
          {loading ? "Registering..." : "Register"}
        </button>

      </form>

    </div>
  );

}

export default Register;
```

We have now brought together:
- Form Handling — Lesson 4.10
- Error Handling — Lesson 4.12
- Loading States — Lesson 4.13
- API Service Layer — Lesson 4.9

**Login integration**

The Login form follows the same pattern:
```
import { loginUser } from "../../services/authService";

const handleSubmit = async (e) => {

  e.preventDefault();

  setError("");

  try {

    setLoading(true);

    const response = await loginUser(formData);

    // Pass the authentication result to the
    // authentication mechanism established
    // in our authentication module.

    console.log("Login successful:", response);

  } catch (err) {

    setError(getErrorMessage(err));

  } finally {

    setLoading(false);

  }

};
```

The exact response handling depends on the JWT response DTO and token-storage strategy already established in our authentication module. Do not assume the backend returns a particular field name without checking its DTO.

For production, authentication credentials and tokens must be handled carefully. Never expose secret keys in frontend code.

## 9. Understanding the complete CRUD integration
CRUD stands for:
- Create
- Read
- Update
- Delete

Our React frontend communicates with Spring Boot through HTTP methods.

|Operation	|HTTP method|	Example|
|-----------|-----------|----------|
|Create	|POST|	`/students`|
|Read all|	GET|	`/students`|
|Read one|	GET	|`/students/1`|
|Update	|PUT	|`/students/1`|
|Partial update|	PATCH|	`/students/1`|
|Delete	|DELETE|	`/students/1`|

For example, when a student is created:
```
User fills React form
        |
        v
React validates input
        |
        v
studentService.createStudent()
        |
        v
Axios POST request
        |
        v
Spring Boot Controller
        |
        v
Service Layer
        |
        v
Repository
        |
        v
PostgreSQL saves record
        |
        v
Backend sends response
        |
        v
React displays result
```

This is the same integration pattern we'll reuse for other project features.

## 10. Testing frontend-backend integration
We should test our integration systematically rather than assuming that successful compilation means everything works.

### Step 1 — Start PostgreSQL
Ensure the database is running and Spring Boot can connect to it.

### Step 2 — Start Spring Boot
Run your backend using your IDE or:
```
./mvnw spring-boot:run
```

On Windows:
```
mvnw.cmd spring-boot:run
```

### Step 3 — Start React
Inside the frontend folder:
```
npm run dev
```

### Step 4 — Verify API requests
Open your browser's Developer Tools:
1. Open the Network tab.
2. Visit Student Dashboard.
3. Look for the /students request.
4. Inspect its HTTP status.
5. Inspect the response body.

### Step 5 — Test different scenarios
|Scenario	|Expected result|
|-----------|---------------|
|Backend running, valid request|	Data displayed|
|Backend unavailable|	Network error displayed|
|Invalid endpoint|	404 response handled|
|Unauthorized request|	Authentication error handled|
|Empty student list|	No students message displayed|
|Successful registration|	Success message displayed|

#### Integration debugging checklist
- React application starts successfully.
- Axios base URL is configured.
- Backend endpoint mappings match service URLs.
- CORS permits the frontend origin.
- Request and response DTOs match.
- Error and loading states work correctly.

## 11. Common integration problems
|Problem	|Possible reason|	What to check|
|-----------|---------------|----------------|
|Network Error|	Backend unavailable or CORS issue|	Backend logs and browser console|
|404 Not Found	|Incorrect endpoint	|Controller @RequestMapping|
|401 Unauthorized|	Missing or invalid authentication|	JWT and security configuration|
|403 Forbidden	|Insufficient permission or CORS/security configuration	|Spring Security rules|
|400 Bad Request|	Invalid request body|	Request DTO and validation|
|500 Internal Server Error|	Backend exception|	Spring Boot logs|
|Data not displayed	|Response shape mismatch|	Network response and DTO|

A useful debugging habit is to inspect both the browser Network tab and the Spring Boot console.

The browser tells you what the frontend received. The backend logs often explain why the server produced that response.

## 12. Final frontend architecture
After completing Module 4, our frontend architecture should look approximately like this:
```
frontend/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── auth/
│   │   │   └── ProtectedRoute.jsx
│   │   └── common/
│   │       ├── ErrorBoundary.jsx
│   │       └── Loading.jsx
│   │
│   ├── context/
│   │   └── AuthContext.jsx
│   │
│   ├── layouts/
│   │   ├── PublicLayout.jsx
│   │   ├── StudentLayout.jsx
│   │   └── AdminLayout.jsx
│   │
│   ├── pages/
│   │   ├── auth/
│   │   │   ├── Login.jsx
│   │   │   └── Register.jsx
│   │   ├── student/
│   │   │   └── StudentDashboard.jsx
│   │   └── admin/
│   │
│   ├── services/
│   │   ├── api.js
│   │   ├── authService.js
│   │   └── studentService.js
│   │
│   ├── utils/
│   │   └── errorHandler.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .env
├── .env.production
├── package.json
└── vite.config.js
```
