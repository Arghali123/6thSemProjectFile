# **Lesson 4.2 — React Fundamentals**

## **1. What is React?**

React is a JavaScript library used to develop interactive user interfaces.

In traditional HTML development, we might write:

```
<h1>Student Management System</h1>
<button>Login</button>
```

React allows us to create reusable UI elements using components.

For example:

```
function App() {
  return (
    <div>
      <h1>Student Management System</h1>
      <button>Login</button>
    </div>
  )
}

export default App
```

Instead of managing the entire UI in one file, we divide it into smaller components.

## **2. JSX (JavaScript XML)**

Concept 1

JSX is a syntax extension for JavaScript that allows us to write HTML-like markup inside JavaScript.

Example:

```
const element = <h1>Hello React!</h1>
```

This is JSX.

Without JSX, we could create the same element using:

```
const element = React.createElement(
  'h1',
  null,
  'Hello React!'
)
```

JSX makes React code easier to read and write.

### **Important JSX rules**

**Rule 1: Return a single parent element**

Incorrect:

```
function App() {
  return (
    <h1>Hello</h1>
    <p>Welcome</p>
  )
}
```

Correct:

```
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>Welcome</p>
    </div>
  )
}
```

Alternatively, use React Fragment:

```
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome</p>
    </>
  )
}
```

**Rule 2: Use&#x20;**`className`**&#x20;instead of&#x20;**`class`

HTML:

```
<div class="container"></div>
```

JSX:

```
<div className="container"></div>
```

**Rule 3: JavaScript expressions use curly braces**

```
function App() {
  const studentName = "Alex"

  return (
    <h1>Welcome, {studentName}</h1>
  )
}
```

Output:

```
Welcome, Alex
```

We can also perform JavaScript calculations:

```
function App() {
  const a = 10
  const b = 20

  return <h1>Result: {a + b}</h1>
}
```

Output: `Result: 30`

**Rule 4: JSX elements must be properly closed**

```
<img src="student.png" alt="Student" />

<input type="text" />
```

### **JSX summary**

| HTML                    | JSX                        |
| ----------------------- | -------------------------- |
| `class`                 | `className`                |
| `for`                   | `htmlFor`                  |
| Inline event attributes | `onClick`, `onChange`      |
| Multiple root elements  | Wrap in parent or Fragment |
| JavaScript expressions  | `{expression}`             |

## **3. Components in React**

Concept 2

A component is an independent and reusable piece of UI.

Think about our Student Management System.

We need:

- Navbar
- Sidebar
- Login Form
- Student Dashboard
- Profile
- Admin Dashboard

Instead of writing everything inside `App.jsx`, we'll create separate components.

### **Step 1 — Create a component**

Create this file:

`src/components/Navbar.jsx`

```
function Navbar() {
  return (
    <nav>
      <h2>Student Management System</h2>
    </nav>
  )
}

export default Navbar
```

We've created our first reusable component.

### **Step 2 — Import the component**

Open `src/App.jsx`.

```
import Navbar from './components/Navbar'

function App() {
  return (
    <div>
      <Navbar />

      <h1>Welcome to our application</h1>
    </div>
  )
}

export default App
```

Now our Navbar component is displayed inside App.

### **How component communication works**

**App.jsx**

Parent Component

**Navbar.jsx**

Child Component

The parent component can pass information to the child through props, which we'll learn next.

### **Component naming rules**

1. Component names should start with a capital letter.
2. Components should generally be reusable.
3. A component should return JSX.
4. Components can be imported and exported.

For example:

```
function StudentCard() {
  return <h2>Student Information</h2>
}
```

`StudentCard` is valid.

`studentCard` is not a valid convention for a React component.

## **4. Props in React**

Concept 3

Props stands for **Properties**.

Props allow a parent component to pass data to a child component.

Imagine our application has 100 students.

We don't want to create 100 different components with different student information.

Instead, we create one reusable StudentCard component and pass different information through props.

### **Step 1 — Create StudentCard**

Create:

`src/components/StudentCard.jsx`

```
function StudentCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>Email: {props.email}</p>
      <p>Course: {props.course}</p>
    </div>
  )
}

export default StudentCard
```

### **Step 2 — Pass props from App.jsx**

```
import StudentCard from './components/StudentCard'

function App() {
  return (
    <div>
      <StudentCard
        name="Alex"
        email="alex@gmail.com"
        course="Computer Science"
      />

      <StudentCard
        name="John"
        email="john@gmail.com"
        course="Information Technology"
      />
    </div>
  )
}

export default App
```

### **Expected output**

**Alex**

alex\@gmail.com

Computer Science

**John**

john\@gmail.com

Information Technology

Notice something important?

We created only one StudentCard component but reused it twice with different information.

That's the power of props.

### **Step 3 — Destructuring props**

Instead of writing:

```
function StudentCard(props) {
  return <h2>{props.name}</h2>
}
```

We can write:

```
function StudentCard({ name, email, course }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
      <p>{course}</p>
    </div>
  )
}
```

Both approaches work.

Destructuring simply makes our code cleaner.

### **Important: Props are read-only**

A child component should not directly modify its props.

For example, this is incorrect:

```
function StudentCard(props) {
  props.name = "Updated Name"

  return <h2>{props.name}</h2>
}
```

If data needs to change, React state is the appropriate mechanism.

## **5. State in React**

Concept 4

State is data managed inside a component that can change over time.

For example, in our project:

- Login status
- Form input values
- Sidebar visibility
- Dashboard notifications
- Loading status

These are examples of data that may be managed using state.

React provides a Hook called `useState()` for managing state.

### **Step 1 — Understand useState()**

Basic syntax:

```
const [value, setValue] = useState(initialValue)
```

There are three parts:

| Part           | Meaning                  |
| -------------- | ------------------------ |
| `value`        | Current state            |
| `setValue`     | Function to update state |
| `initialValue` | Starting value           |

### **Step 2 — Create a counter**

Open `App.jsx`.

```
import { useState } from 'react'

function App() {

  const [count, setCount] = useState(0)

  return (
    <div>
      <h1>Counter: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrease
      </button>
    </div>
  )
}

export default App
```

### **How does it work?**

Initially:

```
count = 0
```

When the Increase button is clicked:

```
setCount(count + 1)
```

React updates the state and renders the component again.

The UI automatically displays the updated value.

### **Interactive example**

Try the following counter to understand state updates.

Interactive React state demonstration

# **0**

&#x20;Decrease Increase

Reset

Each click changes the state and updates the displayed number.

### **Step 3 — Understanding state with our project**

Imagine we want to show whether a student is logged in.

```
import { useState } from 'react'

function App() {

  const [isLoggedIn, setIsLoggedIn] = useState(false)

  return (
    <div>
      {isLoggedIn ? (
        <h1>Welcome Student!</h1>
      ) : (
        <h1>Please Login</h1>
      )}

      <button onClick={() => setIsLoggedIn(true)}>
        Login
      </button>
    </div>
  )
}

export default App
```

Initially:

```
Please Login
```

After clicking Login:

```
Welcome Student!
```

Here, we use state to control what the UI displays.

Note: This is only a frontend demonstration, not real authentication. Actual authentication will be implemented using our Spring Boot backend and JWT.

## **6. Props vs State**

This is one of the most important React concepts.

| Props                                | State                                        |
| ------------------------------------ | -------------------------------------------- |
| Passed from parent to child          | Managed within a component                   |
| Read-only to the receiving component | Updated using a state setter                 |
| Used to share data                   | Used to manage changing data                 |
| Controlled by parent                 | Controlled by the component owning the state |

### **Real project example**

Suppose our StudentCard receives a student's name.

```
<StudentCard name="Alex" />
```

Here, `name` is a prop.

But suppose the student dashboard has a sidebar that can be opened and closed.

```
const [isSidebarOpen, setIsSidebarOpen] = useState(true)
```

Here, `isSidebarOpen` is state.

Remember:

**Props pass data. State manages changing data.**

## **7. Organizing our React project**

Now that we understand components, let's prepare our initial folder organization.

We'll gradually expand this structure throughout Module 4.

```
frontend/
│
├── public/
│
├── src/
│   │
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   └── StudentCard.jsx
│   │
│   ├── pages/
│   │
│   ├── layouts/
│   │
│   ├── services/
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── package.json
└── vite.config.js
```

