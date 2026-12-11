
## **2.16.1 What is Security Architecture?**

Security Architecture defines how we protect our application, users, database, APIs, and sensitive information from unauthorized access.

In our AI Skill & Career Management Platform, we have important information such as:

- Student names and email addresses.
- Passwords.
- Assessment results.
- Student skills and career goals.
- AI-generated recommendations.

We must protect this information.

For example, suppose Student A logs into our platform.

Student A should only be able to access their own assessment results, not Student B's private results.

This is where security architecture becomes important.

## **2.16.2 Authentication vs Authorization**

These are two important security concepts.

**1. Authentication — Who are you?**

Authentication verifies the identity of a user.

Example:

A student enters:

```
Email: student@gmail.com
Password: ********
```

Spring Boot verifies the credentials.

If they are valid, the user is authenticated.

**2. Authorization — What are you allowed to access?**

Authorization determines what an authenticated user can do.

Example:

| User Role | Permissions                                          |
| --------- | ---------------------------------------------------- |
| Student   | View own profile, assessments and recommendations    |
| Admin     | Manage users, skills, careers and learning resources |

Remember:

- Authentication = Identity verification.
- Authorization = Permission checking.

**Simple example**

**Authentication**

Is this person really Student A?

**Authorization**

Is Student A allowed to access this assessment result?

**Access granted if both checks pass.**

## **2.16.3 What is JWT Authentication?**

JWT stands for **JSON Web Token**.

It is a token commonly used to authenticate users in REST API applications.

Let's understand it using our project.

Suppose a student successfully logs in.

**Step 1 — Login request**

React sends the credentials to Spring Boot:

```
POST /api/v1/auth/login
```

**Step 2 — Backend verifies credentials**

Spring Boot verifies the submitted credentials against the stored user information.

**Step 3 — Backend generates a JWT**

If the credentials are valid, Spring Boot generates a signed JWT.

**Step 4 — React receives the token**

React uses the token when making requests to protected APIs.

For example:

```
GET /api/v1/users/me
Authorization: Bearer <JWT_TOKEN>
```

**Step 5 — Spring Boot validates the token**

Spring Boot checks the token's signature, expiration, and relevant claims before allowing access.

<img src="./Phase2_Images/Phase4.16_Fig1.PNG" alt="Phase2.16 Fig1"/>

Important: JWT is signed, not automatically encrypted. Never put passwords or other sensitive information inside its payload.

## **2.16.4 Password Security — Hashing**

How should we store user passwords in PostgreSQL?

Consider two approaches.

**Approach A — Plain Text Password**

Never use

```
user_id | email              | password
1       | student@gmail.com  | mypassword123
```

Anyone who obtains the database contents could read the passwords.

**Approach B — Hashed Password**

Recommended

```
user_id | email             | password_hash
1       | student@gmail.com | $2a$12$...
```

Passwords are stored using a secure password-hashing algorithm such as BCrypt or Argon2.

During login, Spring Security verifies the submitted password against the stored hash.

Remember: Password hashing is different from ordinary encryption. Password hashes are designed to be one-way.

## **2.16.5 API Security**

We must protect our Spring Boot APIs.

For example, consider:

```
GET /api/v1/assessment-results/101
```

A student should not be able to access another student's result simply by changing `101` to another ID.

Spring Boot must verify that the requested result belongs to the authenticated student or that the user has an appropriate administrative permission.

Some important API security practices:

| Security practice | Purpose                          |
| ----------------- | -------------------------------- |
| Authentication    | Verify user identity             |
| Authorization     | Control access permissions       |
| Input validation  | Reject invalid input             |
| HTTPS             | Protect data during transmission |
| Rate limiting     | Reduce excessive requests        |
| Password hashing  | Protect stored passwords         |
| DTOs              | Control exposed response data    |

## **2.16.6 Protecting Gemini API Credentials**

Remember our Lesson 2.15 architecture?

React communicates with Gemini through Spring Boot.

We must keep the Gemini API key in backend environment variables.

Example:

```
gemini.api.key=${GEMINI_API_KEY}
```

The actual key should be configured in the deployment environment, not committed to GitHub.

Our communication should look like:

```
React
  |
  v
Spring Boot
  |
  v
Gemini API
```

Never expose the Gemini API key in React environment variables that are bundled into publicly accessible frontend code.

## **2.16.7 Understanding Data Flow Architecture**

Now let's understand how data travels through our complete application.

Suppose a student logs in and requests career recommendations.

<img src="./Phase2_Images/Phase4.16_Fig2.PNG" alt="Phase2.16 Fig2"/>

This is the data flow we will use as a foundation for our final architecture diagram in Lesson 2.17.

## **2.16.8 Important Security Concepts Summary**

| Concept               | Meaning                                             |
| --------------------- | --------------------------------------------------- |
| Authentication        | Verify who the user is                              |
| Authorization         | Determine what the user can access                  |
| JWT                   | Signed token used for authentication                |
| BCrypt                | Password-hashing algorithm                          |
| HTTPS                 | Encrypted communication channel                     |
| Input Validation      | Check incoming data                                 |
| Environment Variables | Store configuration and secrets outside source code |
| Rate Limiting         | Restrict excessive requests                         |
