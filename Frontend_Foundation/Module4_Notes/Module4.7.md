# **Lesson 4.7 — Sidebar**

## **1. What is a Sidebar?**

A Sidebar is a vertical navigation section generally displayed on the left side of a dashboard.

It helps users navigate between different sections of an application.

For our project, students and administrators will have different sidebar menus.


**Student Sidebar**

Dashboard, Profile, My Skills, Settings


**Admin Sidebar**

Dashboard, Users, Reports, Settings

### **Navbar vs Sidebar**

| Navbar                      | Sidebar                      |
| --------------------------- | ---------------------------- |
| Usually horizontal          | Usually vertical             |
| Usually at the top          | Usually on the left          |
| Main application navigation | Dashboard section navigation |
| Home, Login, Register       | Dashboard, Profile, Users    |

## **2. Why do we need a Sidebar?**

Imagine a student logs into our application.

They may need to access:

- Student Dashboard
- My Profile
- My Skills
- Learning Progress
- Settings

Without a Sidebar, we would need to place all these navigation links somewhere else.

A Sidebar makes dashboard navigation organized and accessible.

## **3. Create the folder structure**

We already introduced these folders in Lesson 4.5.

Our current structure will be:

```plaintext
src/
├── components/
│   ├── common/
│   │   ├── Navbar.jsx
│   │   └── Footer.jsx
│   │
│   ├── student/
│   │   └── StudentSidebar.jsx
│   │
│   └── admin/
│       └── AdminSidebar.jsx
│
├── layouts/
│   ├── PublicLayout.jsx
│   ├── StudentLayout.jsx
│   └── AdminLayout.jsx
│
└── pages/
    ├── student/
    └── admin/
```

We'll create separate Sidebar components because student and admin users need different navigation options.

## **4. Build the StudentSidebar component**

Create:

`src/components/student/StudentSidebar.jsx`

```javascript
import { NavLink } from "react-router";

function StudentSidebar() {
  return (
    <aside className="sidebar">

      <h3>Student Menu</h3>

      <nav className="sidebar-links">

        <NavLink to="/student/dashboard">
          Dashboard
        </NavLink>

        <NavLink to="/student/profile">
          My Profile
        </NavLink>

        <NavLink to="/student/skills">
          My Skills
        </NavLink>

        <NavLink to="/student/progress">
          Learning Progress
        </NavLink>

        <NavLink to="/student/settings">
          Settings
        </NavLink>

      </nav>

    </aside>
  );
}

export default StudentSidebar;
```

### **Understanding the code**

**A. Import NavLink**

```javascript
import { NavLink } from "react-router";
```

We use `NavLink` because it can identify the currently active route.

**B. Create the Sidebar**

```javascript
<aside className="sidebar">
```

The HTML `aside` element represents content that is related to the main content.

**C. Add navigation links**

```javascript
<NavLink to="/student/dashboard">
  Dashboard
</NavLink>
```

When the user clicks Dashboard, React Router navigates to the corresponding route.

**D. Why use NavLink instead of Link?**

Because we want to highlight the currently selected Sidebar item.

For example, when the URL is:

```plaintext
/student/profile
```

The Profile navigation item should appear active.

## **5. Build the AdminSidebar component**

Create:

`src/components/admin/AdminSidebar.jsx`

```javascript
import { NavLink } from "react-router";

function AdminSidebar() {
  return (
    <aside className="sidebar">

      <h3>Admin Menu</h3>

      <nav className="sidebar-links">

        <NavLink to="/admin/dashboard">
          Dashboard
        </NavLink>

        <NavLink to="/admin/users">
          Manage Users
        </NavLink>

        <NavLink to="/admin/reports">
          Reports
        </NavLink>

        <NavLink to="/admin/settings">
          Settings
        </NavLink>

      </nav>

    </aside>
  );
}

export default AdminSidebar;
```

### **Why separate StudentSidebar and AdminSidebar?**

Because they serve different user roles.

| StudentSidebar    | AdminSidebar    |
| ----------------- | --------------- |
| Student Dashboard | Admin Dashboard |
| My Profile        | Manage Users    |
| My Skills         | Reports         |
| Learning Progress | Settings        |

This also makes future role-specific changes easier.

## **6. Add active navigation styling**

We want the currently selected Sidebar item to have a different appearance.

Update the `NavLink` elements in `StudentSidebar.jsx` like this:

```javascript
<NavLink
  to="/student/dashboard"
  className={({ isActive }) =>
    isActive ? "sidebar-link active" : "sidebar-link"
  }
>
  Dashboard
</NavLink>
```

Apply the same pattern to the other navigation links.

For the admin Sidebar, use the same class names.

### **Why is this useful?**

When the student visits `/student/dashboard`, the Dashboard link becomes active.

When they visit `/student/profile`, the Profile link becomes active.

This improves navigation clarity.

## **7. Style the Sidebar using CSS**

Open:

`src/index.css`

Add the following:

```css
.sidebar {
  width: 240px;
  min-height: calc(100vh - 60px);

  padding: 24px 16px;

  background-color: #f8fafc;
  border-right: 1px solid #e2e8f0;
}

.sidebar h3 {
  margin-bottom: 24px;
  color: #1e293b;
}

.sidebar-links {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.sidebar-link {
  display: block;

  padding: 12px 14px;

  text-decoration: none;
  color: #334155;

  border-radius: 6px;
}

.sidebar-link:hover {
  background-color: #e2e8f0;
}

.sidebar-link.active {
  background-color: #dbeafe;
  color: #1d4ed8;
  font-weight: bold;
}
```

This CSS provides:

- A fixed Sidebar width.
- Vertical navigation links.
- Hover effects.
- Active link highlighting.
- A light background.

## **8. Integrate Sidebar with StudentLayout**

Remember our Lesson 4.5, where we created `StudentLayout`.

Now we'll integrate our StudentSidebar into it.

**File:&#x20;**`src/layouts/StudentLayout.jsx`

```javascript
import Navbar from "../components/common/Navbar";
import StudentSidebar from "../components/student/StudentSidebar";
import { Outlet } from "react-router";

function StudentLayout() {
  return (
    <>
      <Navbar />

      <div className="dashboard-layout">

        <StudentSidebar />

        <main className="dashboard-content">
          <Outlet />
        </main>

      </div>
    </>
  );
}

export default StudentLayout;
```

Add the dashboard layout CSS:

```css
.dashboard-layout {
  display: flex;
  min-height: calc(100vh - 60px);
}

.dashboard-content {
  flex: 1;
  padding: 30px;
  min-width: 0;
}
```

The resulting structure:

//paste 1
<svg xmlns="http://www.w3.org/2000/svg" width="819" height="363" viewBox="0 0 819 363" font-family="'Segoe UI', system-ui, sans-serif" xmlns:c2pa="http://c2pa.org/manifest">
  <rect x="4.5" y="14.5" width="799" height="341" rx="14" fill="#fcfcfc" stroke="#e3e3e3"/>
  <text x="404" y="69" font-size="19" font-weight="600" fill="#111" text-anchor="middle">Navbar</text>
  <text x="35" y="141" font-size="19" font-weight="600" fill="#111">Student Sidebar</text>
  <g font-size="15" fill="#666">
    <text x="35" y="181">Dashboard</text>
    <text x="35" y="216">My Profile</text>
    <text x="35" y="251">My Skills</text>
    <text x="35" y="286">Progress</text>
    <text x="35" y="321">Settings</text>
  </g>
  <rect x="291.5" y="102.5" width="496" height="237" rx="9" fill="none" stroke="#e3e3e3"/>
  <text x="539.5" y="219" font-size="19" font-weight="600" fill="#111" text-anchor="middle">Outlet</text>
  <text x="539.5" y="243" font-size="15" fill="#666" text-anchor="middle">Student Dashboard or Profile Page</text>
<metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo3MWM1ZWJjYS1lOGNkLTQxNTktYjRjOC1jZWFmNWEyZGE5YzkAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaB94Nk2i9sPH2c/0J/SFeWAAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDoxZWQ1Mjc5ZS1mMDI0LTRlM2EtYTA0OC0wNmM2YzBhN2ZkZDNscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNor4LxNIQhJ9G6KNDxzyHqhQAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggW3dQTFiqLKZ1MKQ3dEjKt9YcAGgbD9vtFDhswj7TZ2akZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaLJlvfZkjW89k71lvsyqXfYAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIDSL0/bqgMRvuzY9O1zm8fd3iSOIKkkm6T6dW1waJeuHZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GQQWZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjcxYzVlYmNhLWU4Y2QtNDE1OS1iNGM4LWNlYWY1YTJkYTljOS9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjEwZmEyY2Y3LWU0OGQtNGRhMS05NzcxLTZhMGUxNjI3YjZjNnJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCBbd1BMWKospnUwpDd0SMq31hwAaBsP2+0UOGzCPtNnZqJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggEvw4nbq8ArVfVwp7ruRE0gTNLYwqi6pXb1xW+u/fNDiiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggEoKjU0drb19C5XUzrbGwdEYjn8ynPJlmXJNqc74zDy10Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQCG/MPGVBnBMRDPJWwV3QLx6iIxER/7eX1j1NeXgk6yTDCPBdSFp4p9Su4g9LjlUg90muAzgYCWgQEIVYAX2Eb8=</c2pa:manifest></metadata></svg>

Student Dashboard or Profile Page

## **9. Integrate Sidebar with AdminLayout**

**File:&#x20;**`src/layouts/AdminLayout.jsx`

```javascript
import Navbar from "../components/common/Navbar";
import AdminSidebar from "../components/admin/AdminSidebar";
import { Outlet } from "react-router";

function AdminLayout() {
  return (
    <>
      <Navbar />

      <div className="dashboard-layout">

        <AdminSidebar />

        <main className="dashboard-content">
          <Outlet />
        </main>

      </div>
    </>
  );
}

export default AdminLayout;
```

Now the admin gets their own navigation menu.

## **10. Important: Sidebar navigation does not provide security**

Just like the Navbar, a Sidebar is a user interface component.

Hiding an admin link from students does not prevent them from manually visiting an admin URL.

Later, our authentication and authorization implementation will enforce access permissions through:

```plaintext
React Protected Routes
        ↓
JWT Authentication
        ↓
Spring Security
        ↓
Role-based Authorization
```

Our backend must verify whether the user has the appropriate role.

## **11. Test your Sidebar**

Start your frontend:

```bash
npm run dev
```

Test the following URLs:

| URL                  | Expected result             |
| -------------------- | --------------------------- |
| `/student/dashboard` | Student Sidebar + Dashboard |
| `/student/profile`   | Student Sidebar + Profile   |
| `/admin/dashboard`   | Admin Sidebar + Dashboard   |

Note: Some Sidebar links, such as `/student/skills` and `/admin/users`, are navigation placeholders. Their actual pages and routes can be added when we implement those features.
