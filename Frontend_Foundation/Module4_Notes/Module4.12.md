# Module 4 — Lesson 4.12: Error Handling
## 1. Learning objectives
By the end of this lesson, you'll understand how to:
1. Understand frontend errors.
2. Handle Axios API errors.
3. Use `try-catch` properly.
4. Display meaningful error messages.
5. Handle HTTP status codes.
6. Build reusable error-handling patterns.
7. Prevent application crashes caused by unexpected errors.

## 2. What is error handling?
Error handling is the process of detecting, managing, and communicating errors that occur while an application is running.

Consider our project.

A student opens the dashboard, and React requests student information from Spring Boot.

What happens if:
- The backend server is unavailable?
- The requested student doesn't exist?
- The user submits invalid information?
- The network connection fails?
- The server returns an unexpected response?

Without error handling, users may see confusing behavior or unhandled errors.

With error handling, we can display meaningful messages.

## 3. Understanding frontend error categories
There are several common categories.
|Error type	|Example|
|-----------|-------|
|Network error|Backend server unavailable|
|Client error|Invalid request data|
|Authentication error|HTTP 401|
|Authorization error|HTTP 403|
|Not found	|HTTP 404|
|Server error|HTTP 500|
|Unexpected error|Invalid or unexpected response|

Let's understand HTTP status codes.

**Common HTTP status codes**


### 400 Bad Request
The request contains invalid data.


### 401 Unauthorized
Authentication is missing or invalid.


### 403  Forbidden
The user doesn't have sufficient permission.


### 404 Not Found
The requested resource doesn't exist.


### 500 Internal Server Error
Something went wrong on the server.

Remember: HTTP error responses are different from JavaScript exceptions, but Axios rejects the request promise for unsuccessful HTTP responses by default.

## 4. Handling errors using try-catch
You already learned `try-catch` in JavaScript and used it in our Axios lesson.

Let's revise it.
```
try {
  // Code that might produce an error

} catch (error) {
  // Handle the error
}
```

The `try` block contains code that might fail.

The `catch` block handles the error if it occurs.

Example:
```
try {
  const result = await getAllStudents();

  console.log(result);

} catch (error) {
  console.error("Something went wrong");
}
```

This prevents an unhandled rejected promise in this function.

## 5. Understanding Axios errors
Axios provides useful information about errors.

Consider:
```
try {
  const response = await api.get("/students");

  return response.data;

} catch (error) {

  console.log(error.message);

  console.log(error.response?.status);

  console.log(error.response?.data);
}
```

Let's understand these properties.
|Property	|Purpose|
|-----------|-------|
|`error.message`|	General error description|
|`error.response`	|Server response, if received|
|`error.response.status`|	HTTP status code|
|`error.response.data`|	Response body from backend|
|`error.request`|	Request was made but no response received|

The optional chaining operator `?.` prevents another error when a property is unavailable.

For example:
```
error.response?.status
```

If `response` is undefined, this expression safely returns `undefined`.

## 6. Creating a reusable error handler
We shouldn't repeat the same error-handling logic throughout every component.

Let's create a centralized utility.

Create:

`src/utils/errorHandler.js`
```
export const getErrorMessage = (error) => {

  if (error.response) {

    const status = error.response.status;

    switch (status) {

      case 400:
        return "Invalid request. Please check your input.";

      case 401:
        return "Authentication required. Please log in.";

      case 403:
        return "You don't have permission to perform this action.";

      case 404:
        return "Requested resource was not found.";

      case 500:
        return "Server error. Please try again later.";

      default:
        return "Something went wrong.";
    }

  }

  if (error.request) {
    return "Unable to connect to the server.";
  }

  return error.message || "An unexpected error occurred.";
};
```

**Why create this file?**
Imagine five components call different APIs.

Without a centralized utility, every component might contain its own switch statement.

With this utility:
```
getErrorMessage(error);
```

Every component can reuse the same error-handling logic.

## 7. Using the error handler in React components
Let's update our Student Dashboard.

File:

`src/pages/student/StudentDashboard.jsx`
```
import { useEffect, useState } from "react";

import { getAllStudents } from "../../services/studentService";

import { getErrorMessage } from "../../utils/errorHandler";

function StudentDashboard() {

  const [students, setStudents] = useState([]);

  const [error, setError] = useState("");

  useEffect(() => {

    const fetchStudents = async () => {

      try {

        const data = await getAllStudents();

        setStudents(data);

      } catch (err) {

        setError(getErrorMessage(err));

      }

    };

    fetchStudents();

  }, []);

  return (
    <div>

      <h1>Student Dashboard</h1>

      {error && (
        <p>{error}</p>
      )}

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

**What changed?**

Previously, we used:
```
console.error("Failed to fetch students:", error);
```

Now we use:
```
setError(getErrorMessage(err));
```

This allows React to display an appropriate message in the UI.

Notice that we haven't added loading indicators. Those belong to Lesson 4.13.

## 8. Handling errors in API service functions
We can also handle errors inside the API service layer.

However, we should make an important architectural decision.

Recommended approach for our project: Let service functions propagate errors to the component, and let the component decide how to display them.

Example:

`src/services/studentService.js`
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
```

Why not catch every error here?

Because different components may need different behavior.

For example:
- Login page: display a login-related message.
- Student dashboard: display a student-fetching error.
- Registration page: display a registration-related message.

The service layer should generally handle API communication, while the component handles its UI response.

## 9. Handling errors during form submission
Let's connect this lesson with our previous Form Handling lesson.

Imagine a registration request fails.

Example:
```
import { useState } from "react";

import { getErrorMessage } from "../../utils/errorHandler";

function Register() {

  const [error, setError] = useState("");

  const handleSubmit = async (e) => {

    e.preventDefault();

    setError("");

    try {

      // Registration API call will be connected
      // through the appropriate API service.

      console.log("Submitting registration");

    } catch (err) {

      setError(getErrorMessage(err));

    }

  };

  return (
    <div>

      <h1>Register</h1>

      {error && (
        <p>{error}</p>
      )}

      <form onSubmit={handleSubmit}>

        {/* Registration input fields */}

        <button type="submit">
          Register
        </button>

      </form>

    </div>
  );
}

export default Register;
```

This demonstrates the error-handling structure. The actual registration API call will be connected when we integrate the authentication flow.

## 10. Understanding Error Boundaries
So far, we've handled errors from API requests.

But what if a React component itself crashes during rendering?

For example, a component tries to access a property on an undefined object.

React provides a feature called **Error Boundaries**.

An Error Boundary catches certain rendering errors in its child component tree and displays a fallback UI.

Create:

`src/components/common/ErrorBoundary.jsx`
```
import React from "react";

class ErrorBoundary extends React.Component {

  constructor(props) {
    super(props);

    this.state = {
      hasError: false
    };
  }

  static getDerivedStateFromError(error) {
    return {
      hasError: true
    };
  }

  componentDidCatch(error, errorInfo) {
    console.error("Application error:", error, errorInfo);
  }

  render() {

    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <p>Please refresh the application.</p>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

Now wrap the application in `main.jsx`:
```
import React from "react";
import ReactDOM from "react-dom/client";

import { BrowserRouter } from "react-router";

import App from "./App";

import { AuthProvider } from "./context/AuthContext";

import ErrorBoundary from "./components/common/ErrorBoundary";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>

    <ErrorBoundary>

      <BrowserRouter>

        <AuthProvider>
          <App />
        </AuthProvider>

      </BrowserRouter>

    </ErrorBoundary>

  </React.StrictMode>
);
```

**Important distinction:**

|Error handling method	|Handles|
|try-catch|	Exceptions in code executed inside the try block|
|Axios error handling|	Failed HTTP requests|
|Error Boundary	|Certain errors during React rendering and lifecycle|

Error Boundaries do not automatically catch errors in event handlers or asynchronous callbacks. Those still need appropriate handling.

## 11. Updated project structure
```
src/
├── components/
│   ├── auth/
│   │   └── ProtectedRoute.jsx
│   └── common/
│       └── ErrorBoundary.jsx
│
├── context/
│   └── AuthContext.jsx
│
├── layouts/
├── pages/
│   ├── auth/
│   ├── student/
│   └── admin/
│
├── services/
│   ├── api.js
│   └── studentService.js
│
├── utils/
│   └── errorHandler.js
│
├── App.jsx
└── main.jsx
```
