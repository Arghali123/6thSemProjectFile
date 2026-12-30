# Lesson 4.13 — Loading States
## 1. Learning objectives
By the end of this lesson, you'll understand:

1. What loading states are.
2. Why loading states are important in React.
3. How to manage loading using useState.
4. How to handle loading during Axios API requests.
5. How to build reusable loading components.
6. How to implement loading states in forms.
7. How to prevent duplicate form submissions.

## 2. What is a loading state?
A loading state tells users that an operation is currently being performed and the application is waiting for a result.

Consider our project.

A student opens the dashboard, and React sends an API request to Spring Boot.

The request might take some time.

Without a loading state, the user might see an empty page and assume something is broken.

With a loading state, we can display:

![Module4.13 Fig1](../Module4_Images/Module4.13_Fig1.svg)

After the API request completes, we display the actual student data.

## 3. Understanding the loading lifecycle
A typical API request follows this sequence:

![Module4.13 Fig2](../Module4_Images/Module4.13_Fig2.svg)

The most important rule:

**Always reset the loading state after the request finishes, whether it succeeds or fails.**

We will achieve this using `finally`.

## 4. Managing loading state using useState
Let's begin with a simple example.
```
import { useState } from "react";

function Example() {

  const [loading, setLoading] = useState(false);

  const handleClick = async () => {

    setLoading(true);

    try {

      // Perform an operation here

    } catch (error) {

      console.error(error);

    } finally {

      setLoading(false);

    }

  };

  return (
    <div>

      <button onClick={handleClick}>
        Start Operation
      </button>

      {loading && <p>Loading...</p>}

    </div>
  );
}

export default Example;
```

### Understanding the important lines

#### A. Initial state
```
const [loading, setLoading] = useState(false);
```

Initially, no operation is running.

#### B. Start loading
```
setLoading(true);
```
When an operation starts, we update the loading state.

#### C. Finish loading
```
setLoading(false);
```
When the operation finishes, loading becomes false.

#### D. Conditional rendering
```
{loading && <p>Loading...</p>}
```

The loading message appears only when `loading`is true.

## 5. Using loading states with Axios
Now let's apply this to our actual project.

Suppose we want to retrieve all students from Spring Boot.

Our existing service function is:

`src/services/studentService.js`
```
import api from "./api";

export const getAllStudents = async () => {

  const response = await api.get("/students");

  return response.data;

};
```

We don't need to change this function.

Instead, we'll manage loading in the React component.
**Update StudentDashboard.jsx**

File:

`src/pages/student/StudentDashboard.jsx`
```
import { useEffect, useState } from "react";

import { getAllStudents } from "../../services/studentService";

import { getErrorMessage } from "../../utils/errorHandler";

function StudentDashboard() {

  const [students, setStudents] = useState([]);

  const [loading, setLoading] = useState(true);

  const [error, setError] = useState("");

  useEffect(() => {

    const fetchStudents = async () => {

      try {

        setLoading(true);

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
    return <p>Loading students...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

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

**What did we add?**

Three important pieces:
```
const [loading, setLoading] = useState(true);
```

We initially set loading to true because the component fetches data when it mounts.
```
if (loading) {
  return <p>Loading students...</p>;
}
```

We display the loading message before displaying the dashboard.
```
finally {
  setLoading(false);
}
```

This executes after the `try` or `catch` block, even if the request fails.

Important concept

Using `finally` prevents the loading indicator from remaining visible indefinitely after a handled request failure.

## 6. Creating a reusable Loading component
Imagine our project has:
- Student Dashboard
- Admin Dashboard
- Profile page
- Registration page

We don't want to repeat the same loading UI everywhere.

Let's create a reusable component.

Create:

`src/components/common/Loading.jsx`
```
function Loading({ message = "Loading..." }) {

  return (
    <div className="loading-container">

      <div className="spinner"></div>

      <p>{message}</p>

    </div>
  );

}

export default Loading;
```

Now create the CSS.

`src/components/common/Loading.css`
```
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 30px;
}

.spinner {
  width: 35px;
  height: 35px;

  border: 4px solid #ddd;
  border-top: 4px solid #2563eb;

  border-radius: 50%;

  animation: spin 0.8s linear infinite;
}

@keyframes spin {

  to {
    transform: rotate(360deg);
  }

}
```


Import the CSS into the component:
```
import "./Loading.css";
```

**Using the reusable component**

In StudentDashboard:
```
import Loading from "../../components/common/Loading";

if (loading) {
  return <Loading message="Loading students..." />;
}
```

In AdminDashboard:
```
<Loading message="Loading admin dashboard..." />
```

One component can now serve multiple pages.

![Module4.13](../Module4_Images/Module4.13_Fig3.svg)


## 7. Loading states in Login and Registration forms
Loading states are also important when submitting forms.

For example, when a user clicks Login, we should prevent repeated submissions while the request is being processed.

Let's understand the implementation.
```
import { useState } from "react";

function Login() {

  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e) => {

    e.preventDefault();

    setLoading(true);

    try {

      // Login API request will be placed here.

      console.log("Login request");

    } catch (error) {

      console.error(error);

    } finally {

      setLoading(false);

    }

  };

  return (
    <form onSubmit={handleSubmit}>

      <input
        type="email"
        placeholder="Email"
      />

      <input
        type="password"
        placeholder="Password"
      />

      <button
        type="submit"
        disabled={loading}
      >

        {loading ? "Logging in..." : "Login"}

      </button>

    </form>
  );

}

export default Login;
```

**Important concepts**

**Disable button during loading**
```
disabled={loading}
```

This prevents repeated clicks while the request is running.

**Change button text**
```
{loading ? "Logging in..." : "Login"}
```

The user sees the current operation status.

The same approach can be used for Registration:
```
<button type="submit" disabled={loading}>
  {loading ? "Registering..." : "Register"}
</button>
```

Remember, these examples demonstrate loading behavior. The real authentication API request will be integrated with the backend authentication flow.

## 8. Different types of loading states
In a full-stack application, loading can happen in several situations.

![Module4.13 Fig4](../Module4_Images/Module4.13_Fig4.svg)


For now, our main focus is page loading and button loading.

## 9. Common mistakes to avoid
|Mistake	|Correct approach|
|-----------|----------------|
|Forgetting `setLoading(false)`|	Use `finally`|
|Allowing repeated submissions|	Disable the button|
|Showing data while initial request is pending|	Render a loading state|
|Repeating spinner code everywhere|	Create reusable Loading component|
|Mixing errors with loading state|	Manage separate `loading` and `error` states|

One more important point: when a component unmounts while a request is still running, you should consider cancelling the request or preventing stale state updates. Axios supports cancellation through `AbortController`. We'll use such techniques when they are needed in the project.

## 10. Updated frontend structure
Our relevant structure now looks like:
```
src/
├── components/
│   ├── auth/
│   │   └── ProtectedRoute.jsx
│   └── common/
│       ├── ErrorBoundary.jsx
│       ├── Loading.jsx
│       └── Loading.css
│
├── context/
│   └── AuthContext.jsx
│
├── layouts/
│
├── pages/
│   ├── auth/
│   │   ├── Login.jsx
│   │   └── Register.jsx
│   ├── student/
│   │   └── StudentDashboard.jsx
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
