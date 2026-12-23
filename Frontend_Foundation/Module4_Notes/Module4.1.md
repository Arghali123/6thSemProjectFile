

## **1. What is React?**

**React is a JavaScript library used to build user interfaces.**

It allows us to divide a website into small, reusable pieces called components.

For example, consider our Student Dashboard.

Instead of writing the entire dashboard in one large file, we can divide it into:

- Navbar
- Sidebar
- Dashboard Header
- Statistics Cards
- Student Information
- Footer

Each piece can be an independent React component.

## **2. What is Vite?**

Vite is a frontend development and build tool.

It provides:

1. A fast development server.
2. Hot Module Replacement (HMR).
3. A production build process.
4. React project scaffolding.

**React builds the UI; Vite helps us develop and build the React application.**

## **3. React vs Vite**

| React                    | Vite                        |
| ------------------------ | --------------------------- |
| UI library               | Development/build tool      |
| Creates components       | Runs development server     |
| Manages UI rendering     | Builds production files     |
| Used to build interfaces | Used to support development |

They work together but have different responsibilities.

## **4. Setting up our React project**

Before proceeding, ensure you have:

- Node.js installed
- npm installed
- VS Code installed

Check your installations in the terminal:

```
node -v
npm -v
```

If both commands return version numbers, you're ready.

### **Step 1 — Create the React application**

Open your terminal in your main project directory.

Execute:

```
npm create vite@latest frontend
```

Vite will ask you to select:

- Framework: React
- Variant: JavaScript

We'll use JavaScript initially to focus on React fundamentals.

### **Step 2 — Enter the project directory**

```
cd frontend
```

### **Step 3 — Install dependencies**

```
npm install
```

This installs the packages required by the project.

### **Step 4 — Start the development server**

```
npm run dev
```

Vite will display a local development URL, usually:

```
http://localhost:5173
```

Open that URL in your browser.


Congratulations! Your React development environment is running.

## **5. Understanding the initial folder structure**

After creating the project, you'll see something similar to:

```
frontend/
│
├── node_modules/
│
├── public/
│
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
└── vite.config.js
```

Let's understand the important files.

| File/folder      | Responsibility                |
| ---------------- | ----------------------------- |
| `node_modules/`  | Installed dependencies        |
| `public/`        | Static public assets          |
| `src/`           | Main React source code        |
| `App.jsx`        | Main application component    |
| `App.css`        | App-specific styling          |
| `index.css`      | Global styling                |
| `main.jsx`       | React application entry point |
| `index.html`     | HTML entry page               |
| `package.json`   | Dependencies and scripts      |
| `vite.config.js` | Vite configuration            |

### **Step 6 — Understand main.jsx**

Open `src/main.jsx`.

Initially, it will look similar to:

```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

Let's understand what happens.

1. `StrictMode` helps identify potential problems during development.
2. `createRoot()` creates the React rendering root.
3. `document.getElementById('root')` selects the HTML element where React will render.
4. `App` imports our main React component.
5. `.render()` displays the React application.

The execution flow is:

index.html
|
main.jsx
|
App.jsx
|
Browser UI

## **6. Create your first React component**

Open `src/App.jsx`.

Replace its contents with:

```
function App() {
  return (
    <div>
      <h1>Student Management System</h1>
      <p>Welcome to our application!</p>
    </div>
  )
}

export default App
```

Save the file.

Your browser should automatically update.

Congratulations! You've created your first React component.

**Important concepts:**

- `function App()` defines a React component.
- `return` specifies what the component displays.
- JSX allows us to write HTML-like syntax inside JavaScript.
- `export default App` makes the component available to other files.

## **7. What have we accomplished?**

By completing this lesson, you should understand:

- What React is.
- What Vite is.
- How React and Vite work together.
- How to create a React project.
- How to install dependencies.
- How to run the development server.
- The purpose of `main.jsx` and `App.jsx`.
- How to create your first React component.
