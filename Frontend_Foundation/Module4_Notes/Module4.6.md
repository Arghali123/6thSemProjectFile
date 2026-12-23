# **Lesson 4.6 — Navbar (Navigation Bar)**

## **1. What is a Navbar?**

A Navbar is a navigation component usually displayed at the top of a website. It helps users move between different pages.

For our project, the public Navbar might look like this:


It may contain:

- Application logo or name.
- Home link.
- About link.
- Login button.
- Register button.

Our initial Navbar will be simple. We'll improve it as the project develops.

## **2. Why should Navbar be a reusable component?**

Imagine we have these pages:

```plaintext
Landing Page
Login Page
Register Page
About Page
```

Without a reusable Navbar, we might write the same navigation code inside every page.

This causes:

- Code duplication.
- Difficult maintenance.
- Inconsistent navigation.
- More work when changing the design.

Instead, we create one component:

```plaintext
Navbar.jsx
   |
   ├── Landing Page
   ├── Login Page
   ├── Register Page
   └── About Page
```

**One component, multiple pages.**

## **3. Create the Navbar component**

Open your React frontend project.

Navigate to:

```plaintext
src/
 └── components/
      └── common/
           └── Navbar.jsx
```

If the `common` folder doesn't exist, create it.

**File:&#x20;**`src/components/common/Navbar.jsx`

```javascript
import { Link } from "react-router";

function Navbar() {
  return (
    <nav>
      <div>
        <Link to="/" className="logo">
          Skill Platform
        </Link>
      </div>

      <div>
        <Link to="/">Home</Link>
        <Link to="/login">Login</Link>
        <Link to="/register">Register</Link>
      </div>
    </nav>
  );
}

export default Navbar;
```

Let's understand the important parts.

### **A. Import Link**

```javascript
import { Link } from "react-router";
```

`Link` allows navigation between pages without performing a full browser page reload.

Remember our Lesson 4.4:

- `<a href="">` generally performs normal browser navigation.
- `<Link to="">` performs client-side navigation through React Router.

### **B. Create the Navbar function**

```javascript
function Navbar() {
  return (
    <nav>
      ...
    </nav>
  );
}
```

This is a normal React functional component.

### **C. Application logo**

```javascript
<Link to="/" className="logo">
  Skill Platform
</Link>
```

Clicking the application name navigates to the home page.

### **D. Navigation links**

```javascript
<Link to="/">Home</Link>
<Link to="/login">Login</Link>
<Link to="/register">Register</Link>
```

Each link points to a route we configured in Lesson 4.4.

## **4. Link vs NavLink**

React Router provides two useful navigation components.

| Feature                  | Link                     | NavLink                 |
| ------------------------ | ------------------------ | ----------------------- |
| Navigation               | Yes                      | Yes                     |
| Full page reload avoided | Yes                      | Yes                     |
| Detects active route     | No built-in active state | Yes                     |
| Useful for               | General navigation       | Active navigation menus |

For example:

```javascript
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink to="/">Home</NavLink>
      <NavLink to="/login">Login</NavLink>
      <NavLink to="/register">Register</NavLink>
    </nav>
  );
}

export default Navbar;
```

We can style the currently active link using the `className` callback:

```javascript
<NavLink
  to="/login"
  className={({ isActive }) =>
    isActive ? "active-link" : ""
  }
>
  Login
</NavLink>
```

Here:

- `isActive === true`: The current URL matches the link.
- `isActive === false`: The current URL doesn't match.

This is useful because users can identify which page they are currently visiting.

## **5. Add CSS styling**

A Navbar should be visually clear and consistent.

Create or open:

`src/index.css`

Add:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;

  padding: 16px 40px;

  background-color: white;
  border-bottom: 1px solid #ddd;
}

.logo {
  font-size: 22px;
  font-weight: bold;
  text-decoration: none;
  color: #2563eb;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-links a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.nav-links a:hover {
  color: #2563eb;
}

.nav-links .active-link {
  color: #2563eb;
  font-weight: bold;
}
```

Now update the Navbar component to use these classes.

**Updated&#x20;**`Navbar.jsx`**:**

```javascript
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav className="navbar">

      <NavLink to="/" className="logo">
        Skill Platform
      </NavLink>

      <div className="nav-links">

        <NavLink
          to="/"
          className={({ isActive }) =>
            isActive ? "active-link" : ""
          }
        >
          Home
        </NavLink>

        <NavLink
          to="/login"
          className={({ isActive }) =>
            isActive ? "active-link" : ""
          }
        >
          Login
        </NavLink>

        <NavLink
          to="/register"
          className={({ isActive }) =>
            isActive ? "active-link" : ""
          }
        >
          Register
        </NavLink>

      </div>

    </nav>
  );
}

export default Navbar;
```

## **6. Integrate Navbar with PublicLayout**

Remember that in Lesson 4.5, we created a `PublicLayout`.

The Navbar should be included in that layout, rather than separately inside every public page.

**File:&#x20;**`src/layouts/PublicLayout.jsx`

```javascript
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

Now all routes nested inside `PublicLayout` automatically share the Navbar.

For example:

```plaintext
PublicLayout
    |
    ├── Navbar
    |
    ├── Outlet
    |     ├── LandingPage
    |     ├── LoginPage
    |     └── RegisterPage
    |
    └── Footer
```

**Important:** We're only integrating the Navbar here. We will separately study how to build the dashboard sidebar in Lesson 4.7.

## **7. Test your Navbar**

Start your frontend application:

```bash
npm run dev
```

Open the local development URL shown in your terminal.

Test these things:

- Clicking Skill Platform takes you to `/`.
- Clicking Home takes you to `/`.
- Clicking Login takes you to `/login`.
- Clicking Register takes you to `/register`.
- The active navigation link receives the active CSS class.
- The Navbar appears on all public pages.

If you get an error, check your import paths and make sure your routes are configured correctly.

## **8. Important concepts learned**

| Concept      | Purpose                                   |
| ------------ | ----------------------------------------- |
| Navbar       | Main navigation component                 |
| Link         | Navigate between routes                   |
| NavLink      | Navigate and detect active routes         |
| className    | Apply CSS classes                         |
| isActive     | Detect the currently active route         |
| Reusability  | Share Navbar across multiple pages        |
| PublicLayout | Provide shared structure for public pages |
