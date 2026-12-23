# **Lesson 4.3 — Component Architecture**

Level: Beginner → Intermediate

## **1. What is Component Architecture?**

Component Architecture is the process of organizing a React application into smaller, reusable, maintainable components.

Imagine building our Student Management System.

We need:

- Landing Page
- Login Page
- Registration Page
- Student Dashboard
- Admin Dashboard
- Profile Page

If we write everything inside `App.jsx`, our application will become difficult to maintain.

Instead, we'll divide the application into separate folders and components.

**The main objective is separation of concerns.**

Each component should have a clear responsibility.

For example:

| Component       | Responsibility               |
| --------------- | ---------------------------- |
| Navbar          | Display navigation           |
| Sidebar         | Display dashboard navigation |
| StudentCard     | Display student information  |
| LoginForm       | Handle login form UI         |
| DashboardLayout | Provide dashboard structure  |

## **2. Understanding the different types of components**

We'll organize our components into four major categories.

### **A. Common Components**

These are reusable components that can be used throughout the application.

Examples:

- Navbar
- Footer
- Button
- Input
- LoadingSpinner
- ErrorMessage

### **B. Page Components**

Page components represent complete application pages.

Examples:

- LandingPage
- LoginPage
- RegisterPage
- ProfilePage
- StudentDashboard
- AdminDashboard

### **C. Layout Components**

Layout components define the common structure shared by multiple pages.

Examples:

- PublicLayout
- StudentLayout
- AdminLayout

For example, the student dashboard and profile page can share the same sidebar and navbar.

### **D. Feature Components**

Feature components belong to a particular application feature.

Examples:

- StudentProfileCard
- StudentList
- AdminUserTable
- ChangePasswordForm

These components are generally organized by their respective features.

## **3. Designing our project folder structure**

Now let's design the actual folder structure for our project.

We'll use the following structure as our frontend architecture.

<img src="../Module4_Images/Module4.1_Fig1.PNG" alt="module4.1 Fig1"/>

Let's understand each folder.

| Folder       | Purpose                        |
| ------------ | ------------------------------ |
| `assets`     | Images and static assets       |
| `components` | Shared UI components           |
| `layouts`    | Common page structures         |
| `pages`      | Complete application pages     |
| `features`   | Feature-specific functionality |
| `services`   | Backend API communication      |
| `hooks`      | Reusable custom hooks          |
| `context`    | Shared React state             |
| `routes`     | Application route definitions  |
| `utils`      | Helper functions               |

We'll introduce these folders gradually rather than creating everything immediately.

## **4. Creating our first structured components**

Let's implement the architecture in our actual React project.

### **Step 1 — Create folders**

Inside `src`, create:

```
src/
├── components/
├── layouts/
├── pages/
├── features/
├── services/
├── hooks/
├── context/
├── routes/
└── utils/
```

### **Step 2 — Create Navbar component**

Create:

`src/components/Navbar.jsx`

```
function Navbar() {
  return (
    <nav>
      <h2>Student Management System</h2>

      <div>
        <a href="/">Home</a>
        <a href="/login">Login</a>
        <a href="/register">Register</a>
      </div>
    </nav>
  )
}

export default Navbar
```

For now, these are simple HTML links. We'll replace them with React Router navigation in Lesson 4.4.

### **Step 3 — Create Footer component**

Create:

`src/components/Footer.jsx`

```
function Footer() {
  return (
    <footer>
      <p>
        © 2026 Student Management System
      </p>
    </footer>
  )
}

export default Footer
```

### **Step 4 — Create LandingPage component**

Create:

`src/pages/LandingPage.jsx`

```
import Navbar from '../components/Navbar'
import Footer from '../components/Footer'

function LandingPage() {
  return (
    <>
      <Navbar />

      <main>
        <h1>Welcome to Student Management System</h1>

        <p>
          Manage student information efficiently.
        </p>
      </main>

      <Footer />
    </>
  )
}

export default LandingPage
```

Notice that LandingPage reuses Navbar and Footer.

We don't need to rewrite those components.

### **Step 5 — Update App.jsx**

```
import LandingPage from './pages/LandingPage'

function App() {
  return <LandingPage />
}

export default App
```

Our component hierarchy now looks like:

<img src="../Module4_Images/Module4.1_Fig2.PNG" alt="Module4.1 Fig2">

## **5. Understanding Layout Architecture**

This is particularly important for our application.

Consider two pages:

1. Student Dashboard
2. Student Profile

Both pages should contain:

- Navbar
- Sidebar
- Main content area

Instead of writing Navbar and Sidebar separately inside both pages, we'll create a reusable layout.

### **Step 1 — Create StudentLayout**

Create:

`src/layouts/StudentLayout.jsx`

```
import Navbar from '../components/Navbar'
import Sidebar from '../components/Sidebar'

function StudentLayout({ children }) {
  return (
    <div>
      <Navbar />

      <div className="dashboard-container">
        <Sidebar />

        <main>
          {children}
        </main>
      </div>
    </div>
  )
}

export default StudentLayout
```

Here, notice:

```
{children}
```

`children` represents the content placed inside the layout component.

### **Step 2 — Create Sidebar**

Create:

`src/components/Sidebar.jsx`

```
function Sidebar() {
  return (
    <aside>
      <h3>Student Menu</h3>

      <ul>
        <li>Dashboard</li>
        <li>Profile</li>
        <li>Settings</li>
      </ul>
    </aside>
  )
}

export default Sidebar
```

### **Step 3 — Use StudentLayout in Dashboard**

Create:

`src/pages/StudentDashboard.jsx`

```
import StudentLayout from '../layouts/StudentLayout'

function StudentDashboard() {
  return (
    <StudentLayout>
      <h1>Student Dashboard</h1>

      <p>Welcome to your dashboard.</p>
    </StudentLayout>
  )
}

export default StudentDashboard
```

### **Step 4 — Use the same layout in Profile**

Create:

`src/pages/ProfilePage.jsx`

```
import StudentLayout from '../layouts/StudentLayout'

function ProfilePage() {
  return (
    <StudentLayout>
      <h1>My Profile</h1>

      <p>View your personal information.</p>
    </StudentLayout>
  )
}

export default ProfilePage
```

Now both pages reuse the same layout.

<img src="../Module4_Images/Module4.1_Fig3.PNG" alt="Module4.1 Fig2">

Only the main content changes. The shared layout remains the same.

This is how professional React applications avoid unnecessary duplication.

## **6. Feature-based architecture**

As our project grows, we may have many components.

For example, the student feature may include:

```
features/
│
├── student/
│   ├── components/
│   │   ├── StudentCard.jsx
│   │   └── StudentList.jsx
│   │
│   ├── pages/
│   │   └── StudentProfile.jsx
│   │
│   └── services/
│       └── studentService.js
│
├── auth/
│   ├── components/
│   ├── pages/
│   └── services/
│
└── admin/
    ├── components/
    ├── pages/
    └── services/
```

Why is this useful?

Suppose we want to modify student-related functionality.

We can find most of the related files inside the `student` feature folder.

This makes our project easier to maintain as new functionality is added.

**Important:** We'll use a practical hybrid approach: shared components remain in `components`, while feature-specific functionality lives inside `features`.

## **7. Component architecture best practices**

Keep these principles in mind throughout development.

| Principle              | Explanation                                       |
| ---------------------- | ------------------------------------------------- |
| Reusability            | Avoid duplicating UI code                         |
| Single responsibility  | Each component should have a clear purpose        |
| Separation of concerns | Separate UI, business logic and API communication |
| Maintainability        | Organize files logically                          |
| Readability            | Use meaningful names                              |
| Composition            | Build larger interfaces from smaller components   |

One important distinction:

- Components handle UI.
- Services handle API communication.
- Hooks handle reusable React logic.
- Context can share state across components.
- Layouts provide common page structures.
