# **Lesson 4.10 — Form Handling**

## **1. Learning objectives**

By the end of this lesson, you will understand how to:

1. Build forms in React.
2. Manage form fields using React state.
3. Implement controlled components.
4. Build a Login form.
5. Build a Registration form.
6. Perform basic input validation.
7. Handle form submissions.

We will focus on form handling only. Protected routes, advanced error handling, and loading states come in later lessons.

## **2. What is form handling?**

Form handling means collecting information from users through input fields and managing that information inside our application.

For our project, users will need forms such as:

**Login form**

Email

Password

Login

**Registration form**

Full name

Email

Password


## **3. Understanding controlled components**

A controlled component is an input whose value is controlled by React state.

For example:

```javascript
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");

  return (
    <div>
      <label>Email</label>

      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <p>Entered email: {email}</p>
    </div>
  );
}

export default LoginForm;
```

Let's understand the important parts.

**A. useState**

```javascript
const [email, setEmail] = useState("");
```

- `email`: stores the current input value.
- `setEmail`: updates the value.
- `""`: initial empty value.

**B. value**

```javascript
value={email}
```

Connects the input field to React state.

**C. onChange**

```javascript
onChange={(e) => setEmail(e.target.value)}
```

Whenever the user types, React updates the state.

**How controlled inputs work**

User types into input

`onChange` event executes

`setEmail()` updates state

React updates the input value

## **4. Managing multiple form fields**

Instead of creating separate state variables for every field, we can use one object.

```javascript
import { useState } from "react";

function RegisterForm() {

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  const handleChange = (e) => {
    const { name, value } = e.target;

    setFormData({
      ...formData,
      [name]: value
    });
  };

  return (
    <form>
      <input
        name="name"
        placeholder="Full name"
        value={formData.name}
        onChange={handleChange}
      />

      <input
        name="email"
        type="email"
        placeholder="Email"
        value={formData.email}
        onChange={handleChange}
      />

      <input
        name="password"
        type="password"
        placeholder="Password"
        value={formData.password}
        onChange={handleChange}
      />
    </form>
  );
}

export default RegisterForm;
```

### **Important concepts**

**The spread operator**

```javascript
...formData
```

Copies the existing properties into a new object.

Without it, updating one field could accidentally remove the other fields.

**Computed property name**

```javascript
[name]: value
```

Updates whichever property matches the input's `name`.

For example, if `name` is `"email"`, React updates the email property.

## **5. Handling form submission**

When users click Login or Register, we need to handle the form submission.

We use the `onSubmit` event.

```javascript
const handleSubmit = (e) => {
  e.preventDefault();

  console.log("Form submitted");
  console.log(formData);
};
```

Why `e.preventDefault()`?

HTML forms normally try to submit and reload the page. We prevent that default browser behavior so React can handle the submission.

Use it inside the form:

```javascript
<form onSubmit={handleSubmit}>

  {/* Input fields */}

  <button type="submit">
    Register
  </button>

</form>
```

**Remember:** `type="submit"` triggers the form's submit event.

## **6. Basic input validation**

Before submitting a form, we should check whether required information has been entered.

Example:

```javascript
const handleSubmit = (e) => {
  e.preventDefault();

  if (!formData.name.trim()) {
    alert("Name is required");
    return;
  }

  if (!formData.email.trim()) {
    alert("Email is required");
    return;
  }

  if (!formData.password) {
    alert("Password is required");
    return;
  }

  console.log("Form data:", formData);
};
```

Here:

- `trim()` removes surrounding whitespace.
- `return` stops execution if validation fails.
- Only valid input reaches the submission logic.

This is basic frontend validation. The backend must also validate incoming data because frontend validation alone cannot guarantee data correctness.

## **7. Building our Login form**

Create:

`src/pages/auth/Login.jsx`

```javascript
import { useState } from "react";

function Login() {

  const [formData, setFormData] = useState({
    email: "",
    password: ""
  });

  const handleChange = (e) => {
    const { name, value } = e.target;

    setFormData({
      ...formData,
      [name]: value
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    if (!formData.email.trim() ||
        !formData.password) {
      alert("Please fill in all fields");
      return;
    }

    console.log("Login data:", formData);
  };

  return (
    <div>
      <h1>Login</h1>

      <form onSubmit={handleSubmit}>

        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formData.email}
          onChange={handleChange}
        />

        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formData.password}
          onChange={handleChange}
        />

        <button type="submit">
          Login
        </button>

      </form>
    </div>
  );
}

export default Login;
```

At this stage, the form collects and validates data locally. We will connect authentication to our backend in the appropriate authentication and integration lessons.

## **8. Building our Registration form**

Create:

`src/pages/auth/Register.jsx`

```javascript
import { useState } from "react";

function Register() {

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: ""
  });

  const handleChange = (e) => {
    const { name, value } = e.target;

    setFormData({
      ...formData,
      [name]: value
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    if (
      !formData.name.trim() ||
      !formData.email.trim() ||
      !formData.password
    ) {
      alert("Please fill in all fields");
      return;
    }

    console.log("Registration data:", formData);
  };

  return (
    <div>
      <h1>Create Account</h1>

      <form onSubmit={handleSubmit}>

        <input
          name="name"
          placeholder="Full name"
          value={formData.name}
          onChange={handleChange}
        />

        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formData.email}
          onChange={handleChange}
        />

        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formData.password}
          onChange={handleChange}
        />

        <button type="submit">
          Register
        </button>

      </form>
    </div>
  );
}

export default Register;
```

## **9. Our frontend folder structure**

After this lesson, the relevant structure will look like:

```plaintext
src/
├── components/
├── layouts/
├── pages/
│   ├── auth/
│   │   ├── Login.jsx
│   │   └── Register.jsx
│   └── student/
├── services/
│   ├── api.js
│   └── studentService.js
├── App.jsx
└── main.jsx
```
