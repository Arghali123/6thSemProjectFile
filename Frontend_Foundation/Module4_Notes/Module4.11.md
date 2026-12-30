# Module 4 — Lesson 4.11: Protected Routes
## 1. Learning objectives
In this lesson, we'll learn:
1. What protected routes are.
2. Why authentication-based route protection is necessary.
3. How to understand authentication state in React.
4. How to create a ProtectedRoute component.
5. How to protect student and admin pages.
6. How to redirect unauthenticated users to Login.

Our goal is to establish the frontend route-protection structure. We'll connect it to the actual JWT authentication flow as part of the appropriate authentication integration.

## 2. What are protected routes?
A protected route is a route that only allows access when certain authentication or authorization conditions are satisfied.

Consider our project:
|Route	|Access|
|-------|------|
|/	|Public|
|/login|	Public|
|/register|Public|
|/student/dashboard|Authenticated student|
|/admin/dashboard|	Authenticated admin|

For example:
- A visitor can access the Login page.
- A logged-in student can access the Student Dashboard.
- A student should not access the Admin Dashboard.
- An unauthenticated visitor should be redirected to Login.

**Important:** Frontend route protection improves navigation and user experience, but it is not a security boundary by itself. Spring Security must independently protect backend endpoints.

## 3. How protected routes work
![Module4.11](../Module4_Images/Module4.11_Fig1.svg)


## 4. Understanding authentication state
React needs to know whether a user is authenticated.

For our initial implementation, we'll use React Context to share authentication state across components.

Create:

`src/context/AuthContext.jsx`
```
import { createContext, useContext, useState } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {

  const [user, setUser] = useState(null);

  const isAuthenticated = user !== null;

  const login = (userData) => {
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider
      value={{
        user,
        isAuthenticated,
        login,
        logout
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```


#### Understanding the code
- `createContext()` creates shared authentication context.
- `AuthProvider` makes authentication state available to child components.
- `user` stores the currently authenticated user's information.
- `isAuthenticated` checks whether a user exists.
- `login()` updates the user.
- `logout()` clears the user.
- `useAuth()` gives components convenient access to this context.

This is a foundational example. It does not yet persist authentication across browser refreshes or verify a JWT.

## 5. Connecting AuthProvider to React
Open:

`src/main.jsx`


Wrap the application with `AuthProvider`.
```
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./App";
import { AuthProvider } from "./context/AuthContext";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>
);
```

Now every component inside App can access authentication context.


## 6. Creating the ProtectedRoute component
Create:

`src/components/auth/ProtectedRoute.jsx`
```
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../../context/AuthContext";

function ProtectedRoute() {

  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

Let's understand the important parts.

## A. useAuth()
```
const { isAuthenticated } = useAuth();
```

Gets the authentication status from our context.

## B. Navigate
```
<Navigate to="/login" replace />
```

Redirects an unauthenticated user to Login.

## C. Outlet
```
return <Outlet />;
```

Renders the nested route that the user is allowed to access.

## 7. Protecting routes using React Router
Now open:

`src/App.jsx`

We'll integrate `ProtectedRoute` with our existing route architecture.
```
import {
  Routes,
  Route
} from "react-router";

import PublicLayout from "./layouts/PublicLayout";
import StudentLayout from "./layouts/StudentLayout";

import Home from "./pages/Home";
import Login from "./pages/auth/Login";
import Register from "./pages/auth/Register";
import StudentDashboard from "./pages/student/StudentDashboard";

import ProtectedRoute from "./components/auth/ProtectedRoute";

function App() {

  return (
    <Routes>

      {/* Public routes */}
      <Route element={<PublicLayout />}>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
      </Route>

      {/* Protected student routes */}
      <Route element={<ProtectedRoute />}>
        <Route element={<StudentLayout />}>
          <Route
            path="/student/dashboard"
            element={<StudentDashboard />}
          />
        </Route>
      </Route>

    </Routes>
  );
}

export default App;
```

Notice the nesting:
```
ProtectedRoute
    |
    └── StudentLayout
            |
            └── StudentDashboard
```

The `ProtectedRoute` checks authentication before rendering the StudentLayout and its nested pages.

If authentication fails, the user is redirected to Login.

## 8. Protecting routes using user roles
Authentication answers:

**Is the user logged in?**

Authorization answers:

**Is the user allowed to access this resource?**

Our project will have two roles:
- `ROLE_STUDENT`
- `ROLE_ADMIN`

We should therefore extend `ProtectedRoute` to support role-based access.

Update:

`src/components/auth/ProtectedRoute.jsx`
```
import { Navigate, Outlet } from "react-router";
import { useAuth } from "../../context/AuthContext";

function ProtectedRoute({ allowedRoles }) {

  const { user, isAuthenticated } = useAuth();

  // Check authentication
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  // Check authorization
  if (
    allowedRoles &&
    !allowedRoles.includes(user.role)
  ) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

**Understanding `allowedRoles`**
```
allowedRoles.includes(user.role)
```

Suppose the current user has:
```
{
  id: 1,
  name: "Student",
  role: "ROLE_STUDENT"
}
```

If the route allows only `ROLE_ADMIN`, the student will be redirected to the Unauthorized page.

Create a simple page:

`src/pages/Unauthorized.jsx`
```
function Unauthorized() {
  return (
    <div>
      <h1>403 - Access Denied</h1>
      <p>You do not have permission to access this page.</p>
    </div>
  );
}

export default Unauthorized;
```

## 9. Protecting student and admin routes
Now we can configure separate route groups.

Update the relevant parts of `App.jsx`:
```
import { Routes, Route } from "react-router";

import PublicLayout from "./layouts/PublicLayout";
import StudentLayout from "./layouts/StudentLayout";
import AdminLayout from "./layouts/AdminLayout";

import Home from "./pages/Home";
import Login from "./pages/auth/Login";
import Register from "./pages/auth/Register";

import StudentDashboard from "./pages/student/StudentDashboard";
import AdminDashboard from "./pages/admin/AdminDashboard";
import Unauthorized from "./pages/Unauthorized";

import ProtectedRoute from "./components/auth/ProtectedRoute";

function App() {
  return (
    <Routes>

      {/* Public routes */}
      <Route element={<PublicLayout />}>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
      </Route>

      {/* Student routes */}
      <Route
        element={
          <ProtectedRoute allowedRoles={["ROLE_STUDENT"]} />
        }
      >
        <Route element={<StudentLayout />}>
          <Route
            path="/student/dashboard"
            element={<StudentDashboard />}
          />
        </Route>
      </Route>

      {/* Admin routes */}
      <Route
        element={
          <ProtectedRoute allowedRoles={["ROLE_ADMIN"]} />
        }
      >
        <Route element={<AdminLayout />}>
          <Route
            path="/admin/dashboard"
            element={<AdminDashboard />}
          />
        </Route>
      </Route>

      <Route path="/unauthorized" element={<Unauthorized />} />

    </Routes>
  );
}

export default App;
```

This gives us the following access rules:

|User	|Student dashboard|	Admin dashboard|
|-------|-----------------|----------------|
|Not logged in|	Redirect to Login|	Redirect to Login|
|`ROLE_STUDENT`|	Allowed|	Unauthorized|
|`ROLE_ADMIN`|	Unauthorized|	Allowed|

Make sure `AdminLayout` and `AdminDashboard` exist in your project before using these routes.

## 10. How does Login update authentication state?
Our Login component must eventually call the `login()`function after successful backend authentication.

For understanding the connection, consider this simplified example:
```
import { useAuth } from "../../context/AuthContext";

function LoginExample() {

  const { login } = useAuth();

  const handleSuccessfulLogin = () => {

    // Example user data for understanding
    const userData = {
      id: 1,
      name: "Student",
      role: "ROLE_STUDENT"
    };

    login(userData);
  };

  return (
    <button onClick={handleSuccessfulLogin}>
      Simulate Login
    </button>
  );
}

export default LoginExample;
```

This is only a demonstration of updating React authentication state. It does not authenticate anyone or verify credentials.

In the real application, the intended flow will be:
```
Login Form
    |
    v
Axios API Service
    |
    v
Spring Boot Authentication API
    |
    v
Verify credentials
    |
    v
Return authentication result / JWT
    |
    v
React updates authentication state
    |
    v
Navigate to authorized dashboard
```

We'll connect this flow to the real backend authentication system rather than treating a frontend state change as proof of identity.

## 11. Important security concepts
There are three things you must remember:

**1. Frontend protection is not enough.**

A user can attempt to access backend APIs without using our React interface. Spring Security must verify authentication and roles on every protected backend endpoint.

**2. Authentication state can disappear on refresh.**

Our current useState implementation resets when the page reloads. Persistent authentication will need to be integrated with the actual authentication mechanism.

**3. Never trust a role supplied only by the frontend.**

The backend must determine and verify the user's actual permissions.

## 12. Updated folder structure
Our relevant frontend structure now looks like this:
```
src/
├── components/
│   └── auth/
│       └── ProtectedRoute.jsx
│
├── context/
│   └── AuthContext.jsx
│
├── layouts/
│   ├── PublicLayout.jsx
│   ├── StudentLayout.jsx
│   └── AdminLayout.jsx
│
├── pages/
│   ├── auth/
│   │   ├── Login.jsx
│   │   └── Register.jsx
│   ├── student/
│   │   └── StudentDashboard.jsx
│   ├── admin/
│   │   └── AdminDashboard.jsx
│   ├── Home.jsx
│   └── Unauthorized.jsx
│
├── services/
│   ├── api.js
│   └── studentService.js
│
├── App.jsx
└── main.jsx
```
