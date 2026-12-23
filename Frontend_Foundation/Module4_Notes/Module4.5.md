# **Lesson 4.5 — Layout Architecture**


## **1. What is Layout Architecture?**

Imagine our project has three types of users:

- **Public users:** Visit the landing page, login, and register.
- **Students:** Access their dashboard, profile, and learning features.
- **Admins:** Manage users and oversee the platform.

Each user type needs a different interface.

For example:

**Public layout**


Navbar + Page Content + Footer

**Student layout**


Navbar + Student Sidebar + Page Content

**Admin layout**


Navbar + Admin Sidebar + Management Content

Instead of writing the same navbar and sidebar on every page, we create reusable **layouts**.

A layout is a common structure that surrounds multiple pages.

## **2. Layout architecture for our project**

We'll create three main layouts:

| Layout          | Used by  | Components             |
| --------------- | -------- | ---------------------- |
| `PublicLayout`  | Visitors | Navbar, Footer         |
| `StudentLayout` | Students | Navbar, StudentSidebar |
| `AdminLayout`   | Admins   | Navbar, AdminSidebar   |

Our component hierarchy will look like this:

<div style="max-width:960px;border:1px solid #e2e2e2;border-radius:20px;background:#fcfcfc;padding:30px 14px 14px 14px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#111;text-align:center;">
  <div style="font-size:20px;font-weight:700;">App</div>
  <div style="font-size:18px;color:#555;margin:16px 0 8px 0;">↓</div>
  <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;">
    <div style="border:1px solid #e2e2e2;border-radius:14px;padding:22px 10px 12px 10px;display:flex;flex-direction:column;">
      <div style="font-size:20px;font-weight:700;margin-bottom:10px;">PublicLayout</div>
      <div style="font-size:16px;color:#666;line-height:1.3;">Navbar<br>Footer</div>
      <div style="border-top:1px solid #ececec;margin:28px 10px 24px 10px;"></div>
      <div style="font-size:16px;line-height:1.3;">Landing<br>Login<br>Register</div>
    </div>
    <div style="border:1px solid #e2e2e2;border-radius:14px;padding:22px 10px 12px 10px;display:flex;flex-direction:column;">
      <div style="font-size:20px;font-weight:700;margin-bottom:10px;">StudentLayout</div>
      <div style="font-size:16px;color:#666;line-height:1.3;">Navbar<br>Sidebar</div>
      <div style="border-top:1px solid #ececec;margin:28px 10px 24px 10px;"></div>
      <div style="font-size:16px;line-height:1.3;">Dashboard<br>Profile</div>
    </div>
    <div style="border:1px solid #e2e2e2;border-radius:14px;padding:22px 10px 12px 10px;display:flex;flex-direction:column;">
      <div style="font-size:20px;font-weight:700;margin-bottom:10px;">AdminLayout</div>
      <div style="font-size:16px;color:#666;line-height:1.3;">Navbar<br>Sidebar</div>
      <div style="border-top:1px solid #ececec;margin:28px 10px 24px 10px;"></div>
      <div style="font-size:16px;line-height:1.3;">Dashboard<br>Users</div>
    </div>
  </div>
</div>

## **3. Create the folder structure**

Inside `src`, organize your files like this:

```
src/
├── components/
│   ├── common/
│   │   ├── Navbar.jsx
│   │   └── Footer.jsx
│   ├── student/
│   │   └── StudentSidebar.jsx
│   └── admin/
│       └── AdminSidebar.jsx
│
├── layouts/
│   ├── PublicLayout.jsx
│   ├── StudentLayout.jsx
│   └── AdminLayout.jsx
│
├── pages/
│   ├── public/
│   │   ├── LandingPage.jsx
│   │   ├── LoginPage.jsx
│   │   └── RegisterPage.jsx
│   ├── student/
│   │   ├── StudentDashboard.jsx
│   │   └── ProfilePage.jsx
│   └── admin/
│       └── AdminDashboard.jsx
│
├── App.jsx
└── main.jsx
```

**Why organize this way?**

- `components/` contains reusable UI pieces.
- `layouts/` contains page structures.
- `pages/` contains complete route-level pages.
- Subfolders separate public, student, and admin features.

## **4. Create shared components**

First, create a reusable Navbar.

**File:&#x20;**`src/components/common/Navbar.jsx`

```
import { Link } from "react-router";

function Navbar() {
  return (
    <nav>
      <h2>Skill Platform</h2>

      <div>
        <Link to="/">Home</Link>
        {" | "}
        <Link to="/login">Login</Link>
        {" | "}
        <Link to="/register">Register</Link>
      </div>
    </nav>
  );
}

export default Navbar;
```

Create a Footer.

**File:&#x20;**`src/components/common/Footer.jsx`

```
function Footer() {
  return (
    <footer>
      <p>© 2026 Skill Platform</p>
    </footer>
  );
}

export default Footer;
```

Now create the student sidebar.

**File:&#x20;**`src/components/student/StudentSidebar.jsx`

```
import { NavLink } from "react-router";

function StudentSidebar() {
  return (
    <aside>
      <h3>Student Menu</h3>

      <NavLink to="/student/dashboard">
        Dashboard
      </NavLink>

      <br />

      <NavLink to="/student/profile">
        My Profile
      </NavLink>
    </aside>
  );
}

export default StudentSidebar;
```

Create the admin sidebar.

**File:&#x20;**`src/components/admin/AdminSidebar.jsx`

```
import { NavLink } from "react-router";

function AdminSidebar() {
  return (
    <aside>
      <h3>Admin Menu</h3>

      <NavLink to="/admin/dashboard">
        Dashboard
      </NavLink>

      <br />

      <NavLink to="/admin/users">
        Manage Users
      </NavLink>
    </aside>
  );
}

export default AdminSidebar;
```

These are simple starter components. We'll improve their styling in our UI styling lessons.

## **5. Create PublicLayout**

**File:&#x20;**`src/layouts/PublicLayout.jsx`

```
import Navbar from "../components/common/Navbar";
import Footer from "../components/common/Footer";
import { Outlet } from "react-router";

function PublicLayout() {
  return (
    <>
      <Navbar />

      <main>
        <Outlet />
      </main>

      <Footer />
    </>
  );
}

export default PublicLayout;
```

Notice this line:

```
<Outlet />
```

It tells React Router where to render the currently matched child page.

For example:

- `/` renders LandingPage.
- `/login` renders LoginPage.
- `/register` renders RegisterPage.

All three pages share the same Navbar and Footer.

## **6. Create StudentLayout**

**File:&#x20;**`src/layouts/StudentLayout.jsx`

```
import Navbar from "../components/common/Navbar";
import StudentSidebar from "../components/student/StudentSidebar";
import { Outlet } from "react-router";

function StudentLayout() {
  return (
    <>
      <Navbar />

      <div className="dashboard-layout">
        <StudentSidebar />

        <main>
          <Outlet />
        </main>
      </div>
    </>
  );
}

export default StudentLayout;
```

The structure is:

```
StudentLayout
│
├── Navbar
│
└── Dashboard Layout
    ├── StudentSidebar
    └── Outlet
        ├── StudentDashboard
        └── ProfilePage
```

## **7. Create AdminLayout**

**File:&#x20;**`src/layouts/AdminLayout.jsx`

```
import Navbar from "../components/common/Navbar";
import AdminSidebar from "../components/admin/AdminSidebar";
import { Outlet } from "react-router";

function AdminLayout() {
  return (
    <>
      <Navbar />

      <div className="dashboard-layout">
        <AdminSidebar />

        <main>
          <Outlet />
        </main>
      </div>
    </>
  );
}

export default AdminLayout;
```

Now our public, student, and admin sections have separate layouts.

## **8. Connect layouts with React Router**

This is where our previous lesson becomes useful.

**File:&#x20;**`src/App.jsx`

```
import { Routes, Route } from "react-router";

import PublicLayout from "./layouts/PublicLayout";
import StudentLayout from "./layouts/StudentLayout";
import AdminLayout from "./layouts/AdminLayout";

import LandingPage from "./pages/public/LandingPage";
import LoginPage from "./pages/public/LoginPage";
import RegisterPage from "./pages/public/RegisterPage";

import StudentDashboard from "./pages/student/StudentDashboard";
import ProfilePage from "./pages/student/ProfilePage";

import AdminDashboard from "./pages/admin/AdminDashboard";

function App() {
  return (
    <Routes>

      {/* Public Routes */}
      <Route element={<PublicLayout />}>
        <Route path="/" element={<LandingPage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<RegisterPage />} />
      </Route>

      {/* Student Routes */}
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

      {/* Admin Routes */}
      <Route path="/admin" element={<AdminLayout />}>
        <Route
          path="dashboard"
          element={<AdminDashboard />}
        />
      </Route>

    </Routes>
  );
}

export default App;
```

**Important:** The child route paths are relative to their parent.

For example:

```
<Route path="/student" element={<StudentLayout />}>
  <Route path="dashboard" element={<StudentDashboard />} />
</Route>
```

The resulting URL is:

```
/student/dashboard
```

You do not need to repeat `/student` in the child path.

## **9. How everything works together**

When someone visits `/student/dashboard`, React Router:

<div style="max-width:820px;border:1px solid #e2e2e2;border-radius:20px;background:#fcfcfc;padding:30px 16px 22px 16px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#111;text-align:center;">
  <div style="font-size:18px;font-weight:700;">URL: /student/dashboard</div>
  <div style="font-size:16px;color:#555;margin:22px 0 12px 0;">↓</div>
  <div style="border:1px solid #e2e2e2;border-radius:12px;background:#fcfcfc;padding:16px 10px;font-size:18px;font-weight:700;">StudentLayout</div>
  <div style="font-size:16px;color:#555;margin:14px 0 12px 0;">↓</div>
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
    <div style="border:1px solid #dcdcdc;border-radius:12px;background:#f3f3f3;padding:16px 10px 14px 10px;">
      <div style="font-size:18px;font-weight:700;margin-bottom:6px;">Navbar</div>
      <div style="font-size:14px;color:#666;">Shared component</div>
    </div>
    <div style="border:1px solid #dcdcdc;border-radius:12px;background:#f3f3f3;padding:16px 10px 14px 10px;">
      <div style="font-size:18px;font-weight:700;margin-bottom:6px;">StudentSidebar</div>
      <div style="font-size:14px;color:#666;">Student navigation</div>
    </div>
  </div>
  <div style="font-size:16px;color:#555;margin:14px 0 14px 0;">↓</div>
  <div style="font-size:18px;font-weight:700;padding-bottom:8px;">Outlet → StudentDashboard</div>
</div>

The same process happens for the public and admin layouts.

## **10. Important security concept**

Important

Creating an `AdminLayout` does **not** make the admin pages secure.

A user could still try to access `/admin/dashboard` directly by entering the URL.

Later, we'll implement:

- Protected routes in React.
- JWT-based authentication.
- Role-based access control.
- Spring Security authorization on the backend.

The backend must enforce permissions. Frontend route protection improves the user experience but is not a replacement for backend security.
