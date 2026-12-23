# **Lesson 4.4 — React Router**



## **1. What is React Router?**

React Router is a routing library that allows users to navigate between different pages of a React application.

Consider our Student Management System.

We need these pages:

| Page              | URL                  |
| ----------------- | -------------------- |
| Landing Page      | `/`                  |
| Login             | `/login`             |
| Register          | `/register`          |
| Student Dashboard | `/student/dashboard` |
| Profile           | `/student/profile`   |
| Admin Dashboard   | `/admin/dashboard`   |

Without a routing library, managing navigation between these pages becomes difficult.

React Router helps us associate URLs with React components.

### **How routing works**


<div style="max-width:864px; margin:0 auto; padding:0 14px 14px; border:1px solid #e2e2e2; border-radius:14px; background:#fcfcfc; text-align:center; font-family:'Segoe UI',system-ui,sans-serif; color:#111;">
  <div style="padding-top:30px; font-size:18px; font-weight:600; line-height:24px;">User enters a URL</div>
  <div style="font-size:13.5px; line-height:20px; color:#555;"><span style="border-bottom:1px dotted #777;">http://localhost:5173/login</span></div>
  <div style="margin:20px 0 8px; font-size:18px; line-height:20px; color:#555;">&#8595;</div>
  <div style="padding:15px 10px; border-radius:8px; background:#e4edfc;">
    <div style="font-size:18px; font-weight:600; line-height:24px;">React Router</div>
    <div style="font-size:13.5px; line-height:20px; color:#555;">Matches the requested URL</div>
  </div>
  <div style="font-size:18px; line-height:36px; color:#555;">&#8595;</div>
  <div style="padding:15px 10px; border-radius:8px; background:#def4ec;">
    <div style="font-size:18px; font-weight:600; line-height:24px;">LoginPage.jsx</div>
    <div style="font-size:13.5px; line-height:20px; color:#555;">Corresponding component is rendered</div>
  </div>
</div>


Corresponding component is rendered

An important concept: React Router supports client-side navigation, so it can change the displayed page without performing a full browser reload.

## **2. Why do we need React Router?**

Imagine we have six pages.

Without a routing solution, we might manually manage which page appears using multiple conditions.

For example:

```
function App() {
  const page = "login"

  if (page === "login") {
    return <LoginPage />
  }

  if (page === "register") {
    return <RegisterPage />
  }

  return <LandingPage />
}
```

This might work for a tiny application, but becomes difficult to maintain as the application grows.

With React Router, we can define routes centrally.

```
<Routes>
  <Route path="/" element={<LandingPage />} />
  <Route path="/login" element={<LoginPage />} />
  <Route path="/register" element={<RegisterPage />} />
</Routes>
```

Much cleaner!

## **3. Installing React Router**

We'll use the modern React Router library.

Open your frontend terminal:

```
npm install react-router
```

This installs the routing library we'll use in our application.

## **4. Understanding important React Router components**

Before implementing routing, understand these five concepts.

| Component       | Responsibility                |
| --------------- | ----------------------------- |
| `BrowserRouter` | Enables browser-based routing |
| `Routes`        | Groups route definitions      |
| `Route`         | Maps a URL to a component     |
| `Link`          | Navigates between pages       |
| `Outlet`        | Displays nested child routes  |

We'll implement each one.

## **5. Creating our application pages**

First, let's create the pages that we'll connect through React Router.

Inside `src/pages/`, create:

```
pages/
├── LandingPage.jsx
├── LoginPage.jsx
├── RegisterPage.jsx
├── StudentDashboard.jsx
├── ProfilePage.jsx
└── AdminDashboard.jsx
```

For now, we'll use simple placeholder components.

**LoginPage.jsx**

```
function LoginPage() {
  return (
    <div>
      <h1>Login</h1>
      <p>Welcome back!</p>
    </div>
  )
}

export default LoginPage
```

**RegisterPage.jsx**

```
function RegisterPage() {
  return (
    <div>
      <h1>Register</h1>
      <p>Create your student account.</p>
    </div>
  )
}

export default RegisterPage
```

**StudentDashboard.jsx**

```
function StudentDashboard() {
  return (
    <div>
      <h1>Student Dashboard</h1>
      <p>Welcome to your dashboard!</p>
    </div>
  )
}

export default StudentDashboard
```

**ProfilePage.jsx**

```
function ProfilePage() {
  return (
    <div>
      <h1>My Profile</h1>
      <p>View your student information.</p>
    </div>
  )
}

export default ProfilePage
```

**AdminDashboard.jsx**

```
function AdminDashboard() {
  return (
    <div>
      <h1>Admin Dashboard</h1>
      <p>Welcome, Administrator!</p>
    </div>
  )
}

export default AdminDashboard
```

You can reuse your existing `LandingPage.jsx`.

## **6. Implementing BrowserRouter**

`BrowserRouter` enables routing using the browser's URL.

Open:

`src/main.jsx`

Update it:

```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router'

import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

Notice:

```
<BrowserRouter>
  <App />
</BrowserRouter>
```

We're wrapping our application inside BrowserRouter.

This makes routing functionality available throughout the application.

**Important:** We only need one BrowserRouter at the application root. Don't wrap every page separately.

## **7. Defining routes using Routes and Route**

Now comes the most important implementation.

Open:

`src/App.jsx`

Replace its contents:

```
import { Routes, Route } from 'react-router'

import LandingPage from './pages/LandingPage'
import LoginPage from './pages/LoginPage'
import RegisterPage from './pages/RegisterPage'
import StudentDashboard from './pages/StudentDashboard'
import ProfilePage from './pages/ProfilePage'
import AdminDashboard from './pages/AdminDashboard'

function App() {
  return (
    <Routes>
      <Route path="/" element={<LandingPage />} />

      <Route path="/login" element={<LoginPage />} />

      <Route path="/register" element={<RegisterPage />} />

      <Route
        path="/student/dashboard"
        element={<StudentDashboard />}
      />

      <Route
        path="/student/profile"
        element={<ProfilePage />}
      />

      <Route
        path="/admin/dashboard"
        element={<AdminDashboard />}
      />
    </Routes>
  )
}

export default App
```

Let's understand this.

```
<Route path="/login" element={<LoginPage />} />
```

There are two important properties:

- `path`: The URL that should match.
- `element`: The React component to display.

For example:

| URL                  | Component        |
| -------------------- | ---------------- |
| `/`                  | LandingPage      |
| `/login`             | LoginPage        |
| `/register`          | RegisterPage     |
| `/student/dashboard` | StudentDashboard |
| `/student/profile`   | ProfilePage      |
| `/admin/dashboard`   | AdminDashboard   |

Now try visiting these URLs manually in your browser.

Your application should display the corresponding page.

## **8. Navigation using Link**

We have created routes, but how can users navigate between pages?

React Router provides the `Link` component.

Consider this:

```
import { Link } from 'react-router'

function Navbar() {
  return (
    <nav>
      <h2>Student Management System</h2>

      <Link to="/">Home</Link>

      <Link to="/login">Login</Link>

      <Link to="/register">Register</Link>
    </nav>
  )
}

export default Navbar
```

Notice:

```
<Link to="/login">Login</Link>
```

The `to` property specifies the destination URL.

### **Link vs HTML anchor tag**

This is an important distinction.

| HTML anchor `<a>`                             | React Router `<Link>`        |
| --------------------------------------------- | ---------------------------- |
| Traditional browser navigation                | Client-side navigation       |
| Can trigger full page reload                  | Avoids full page reload      |
| Uses `href`                                   | Uses `to`                    |
| Not specifically integrated with React Router | Integrated with React Router |

For internal application navigation, prefer `Link`.

For external websites, ordinary anchor tags are appropriate.


## **9. Nested Routing and Outlet**

Important concept

Remember our StudentLayout from Lesson 4.3?

It contains:

- Navbar
- Sidebar
- Main content area

We want the Student Dashboard and Profile pages to share this layout.

We could manually wrap both pages inside StudentLayout, as we learned previously.

But React Router provides a more organized solution: **Nested Routes with Outlet**.

### **Step 1 — Update StudentLayout.jsx**

```
import Navbar from '../components/Navbar'
import Sidebar from '../components/Sidebar'
import { Outlet } from 'react-router'

function StudentLayout() {
  return (
    <div>
      <Navbar />

      <div className="dashboard-container">
        <Sidebar />

        <main>
          <Outlet />
        </main>
      </div>
    </div>
  )
}

export default StudentLayout
```

What is Outlet?

`Outlet` is a placeholder where React Router renders the matched child route.

### **Step 2 — Update App.jsx**

```
import { Routes, Route } from 'react-router'

import LandingPage from './pages/LandingPage'
import LoginPage from './pages/LoginPage'
import RegisterPage from './pages/RegisterPage'
import StudentDashboard from './pages/StudentDashboard'
import ProfilePage from './pages/ProfilePage'
import AdminDashboard from './pages/AdminDashboard'

import StudentLayout from './layouts/StudentLayout'

function App() {
  return (
    <Routes>
      <Route path="/" element={<LandingPage />} />

      <Route path="/login" element={<LoginPage />} />

      <Route path="/register" element={<RegisterPage />} />

      <Route path="/student" element={<StudentLayout />}>

        <Route
          path="dashboard"
          element={<StudentDashboard />}
        />

        <Route
          path="profile"
          element={<ProfilePage />}
        />

      </Route>

      <Route
        path="/admin/dashboard"
        element={<AdminDashboard />}
      />

    </Routes>
  )
}

export default App
```

Notice the nested route:

```
<Route path="/student" element={<StudentLayout />}>

  <Route path="dashboard" element={<StudentDashboard />} />

  <Route path="profile" element={<ProfilePage />} />

</Route>
```

The child paths are relative to the parent.

Therefore:

- `dashboard` becomes `/student/dashboard`.
- `profile` becomes `/student/profile`.

### **How Outlet works**

<div style="max-width:863px; margin:0 auto; padding:14px 14px 19px; border:1px solid #e2e2e2; border-radius:14px; background:#fcfcfc; text-align:center; font-family:'Segoe UI',system-ui,sans-serif; color:#111;">
  <div style="padding:15px 10px; border-radius:8px; background:#e4edfc;">
    <div style="font-size:18px; font-weight:600; line-height:24px;">StudentLayout</div>
    <div style="font-size:13.5px; line-height:20px; color:#555;">Shared Navbar and Sidebar</div>
  </div>
  <div style="font-size:18px; line-height:36px; color:#555;">&#8595;</div>
  <div style="padding:15px 10px; border:1px dashed #1a9e6c; border-radius:8px;">
    <div style="font-size:18px; font-weight:600; line-height:24px;">Outlet</div>
    <div style="font-size:13.5px; line-height:20px; color:#555;">Displays matched child route</div>
  </div>
  <div style="display:flex; margin-top:21px;">
    <div style="flex:1;">
      <div style="font-size:18px; font-weight:600; line-height:24px;">StudentDashboard</div>
      <div style="font-size:13.5px; line-height:20px; color:#555;">/student/dashboard</div>
    </div>
    <div style="flex:1;">
      <div style="font-size:18px; font-weight:600; line-height:24px;">ProfilePage</div>
      <div style="font-size:13.5px; line-height:20px; color:#555;">/student/profile</div>
    </div>
  </div>
</div>

The layout remains the same while Outlet displays different pages.

This is particularly useful when building student and admin dashboards.

## **10. NavLink — Navigation with active states**

We also have `NavLink`.

It works similarly to Link but provides information about whether the current link is active.

This is useful for highlighting the selected sidebar menu.

Example:

```
import { NavLink } from 'react-router'

function Sidebar() {
  return (
    <aside>
      <NavLink to="/student/dashboard">
        Dashboard
      </NavLink>

      <NavLink to="/student/profile">
        Profile
      </NavLink>
    </aside>
  )
}

export default Sidebar
```

We can also apply conditional CSS classes:

```
<NavLink
  to="/student/dashboard"
  className={({ isActive }) =>
    isActive ? 'active-link' : ''
  }
>
  Dashboard
</NavLink>
```

When the URL matches, `isActive` becomes true.

This allows us to highlight the currently selected menu item.

## **11. Handling unknown routes — 404 Page**

What happens if someone visits:

```
http://localhost:5173/unknown-page
```

We should display a meaningful 404 page instead of an empty screen.

Create:

`src/pages/NotFoundPage.jsx`

```
import { Link } from 'react-router'

function NotFoundPage() {
  return (
    <div>
      <h1>404 - Page Not Found</h1>

      <p>The page you are looking for does not exist.</p>

      <Link to="/">Return Home</Link>
    </div>
  )
}

export default NotFoundPage
```

Now add this route to App.jsx:

```
<Route path="*" element={<NotFoundPage />} />
```

The `*` wildcard matches URLs that don't match another defined route.

This is an important part of production-ready routing.

## **12. Understanding the final routing architecture**

Our application routing structure now looks like this:

```
App
│
├── /
│   └── LandingPage
│
├── /login
│   └── LoginPage
│
├── /register
│   └── RegisterPage
│
├── /student
│   └── StudentLayout
│       ├── /student/dashboard
│       │   └── StudentDashboard
│       │
│       └── /student/profile
│           └── ProfilePage
│
├── /admin/dashboard
│   └── AdminDashboard
│
└── *
    └── NotFoundPage
```

**One important security note:** Defining a route does not protect it. Anyone can potentially visit a URL directly. We'll implement authentication-based protected routes in a later lesson and enforce authorization in Spring Security on the backend.

## **13. Programmatic Navigation using useNavigate**

Sometimes we want to navigate users automatically after an action.

For example:

- After successful login → Student Dashboard.
- After successful registration → Login Page.
- After clicking Logout → Landing Page.

For this, React Router provides the `useNavigate()` Hook.

Example:

```
import { useNavigate } from 'react-router'

function LoginPage() {

  const navigate = useNavigate()

  function handleLogin() {
    // Login logic will be implemented later

    navigate('/student/dashboard')
  }

  return (
    <div>
      <h1>Login</h1>

      <button onClick={handleLogin}>
        Login
      </button>
    </div>
  )
}

export default LoginPage
```

Here:

```
navigate('/student/dashboard')
```

Programmatically navigates to the specified route.

Remember, this example only demonstrates navigation. Real login must first be validated by our Spring Boot backend.

### **Link vs NavLink vs useNavigate**

| Feature     | Purpose                            |
| ----------- | ---------------------------------- |
| Link        | Navigate using clickable links     |
| NavLink     | Navigate and identify active links |
| useNavigate | Navigate programmatically          |
