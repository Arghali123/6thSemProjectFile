# Lesson 3.14 — CORS (Cross-Origin Resource Sharing)
**Today's goal:** Configure our Spring Boot backend so our React frontend can communicate with it securely from a different origin.

By the end, you'll understand:
1. What CORS is.
2. What an origin means.
3. Why browsers enforce CORS.
4. What preflight requests are.
5. How to configure CORS in Spring Boot.
6. How to test frontend-backend communication.

## 1. What is CORS?
CORS stands for **Cross-Origin Resource Sharing.**

It is a browser security mechanism that controls whether a webpage from one origin can access resources from another origin.

Let's imagine our project runs locally:

<div style="max-width:720px;border:1px solid #e2e2e2;border-radius:14px;background:#fcfcfc;padding:20px 14px 18px 14px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#111;">
  <div style="padding:0 14px;">
    <div style="display:flex;align-items:center;gap:10px;font-size:17px;font-weight:600;">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#0a6b3a" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>
      <span>React Frontend</span>
    </div>
    <div style="font-size:22px;font-weight:700;color:#0a6b3a;margin:14px 0 8px 0;">localhost:5173</div>
    <div style="font-size:13px;color:#555;">Frontend development server (Vite default)</div>
  </div>
  <div style="text-align:center;margin:10px 0 12px 0;">
    <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#444" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 4v16"/><path d="M3 16l4 4 4-4"/><path d="M17 20V4"/><path d="M13 8l4-4 4 4"/></svg>
    <div style="margin-top:4px;"><span style="display:inline-block;background:#fde3d6;color:#a2410c;font-size:13px;font-weight:700;padding:4px 12px;border-radius:999px;">Cross-origin request</span></div>
  </div>
  <div style="padding:0 14px;">
    <div style="display:flex;align-items:center;gap:10px;font-size:17px;font-weight:600;">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#1565c0" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="8" rx="2"/><rect x="2" y="13" width="20" height="8" rx="2"/><line x1="6" y1="7" x2="6.01" y2="7"/><line x1="6" y1="17" x2="6.01" y2="17"/></svg>
      <span>Spring Boot Backend</span>
    </div>
    <div style="font-size:22px;font-weight:700;color:#1565c0;margin:14px 0 8px 0;">localhost:8080</div>
    <div style="font-size:13px;color:#555;">Backend API server</div>
  </div>
</div>

Both applications use localhost, but their ports are different.

Therefore, they have different origins.

The browser may block frontend JavaScript from accessing the backend response unless the backend allows that origin through CORS.

**Important:** CORS is enforced by browsers. It is not authentication or authorization, and it does not prevent non-browser clients such as Postman from making requests.

## 2. What is an Origin?
An origin consists of three parts:
1. Protocol (scheme)
2. Hostname
3. Port

For example:
```
http://localhost:5173
```

|Component	|Value|
|-----------|-----|
|Protocol	|http|
|Hostname	|localhost|
|Port	|5173|

Compare these origins:

|URL	|Same origin?|
|-------|------------|
|`http://localhost:5173`	|Yes, identical|
|`http://localhost:8080`|	No, different port|
|`https://localhost:5173`	|No, different protocol|
|`http://127.0.0.1:5173`|	No, different hostname|

Even though `localhost` and `127.0.0.1` may point to the same computer, browsers treat them as different origins.

## 3. Why do we need CORS in our project?
Our project has two independent applications:
- React handles the user interface.
- Spring Boot handles business logic and APIs.

For example, React might call:
```
fetch("http://localhost:8080/api/users");
```

But React is running at:
```
http://localhost:5173
```

The browser checks whether the backend permits requests from that origin.

If the backend doesn't permit it, the browser blocks JavaScript from accessing the response and reports a CORS error.

This is why we need to configure CORS in Spring Boot.

## 4. Understanding Preflight Requests
Before configuring CORS, let's understand an important browser concept: **Preflight requests.**

Sometimes, before sending an actual cross-origin request, the browser sends an `OPTIONS` request to check whether the backend permits it.

This is called a preflight request.

For example, our React application sends:
```
POST /api/users/register
Origin: http://localhost:5173
Content-Type: application/json
```

The browser may first send:
```
OPTIONS /api/users/register
Origin: http://localhost:5173
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

The backend responds with permission information, such as:
```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type
```

If the browser's CORS checks pass, it proceeds with the actual request.
React Browser

Wants to send a cross-origin request


<div style="max-width:700px; margin:auto; font-family:system-ui, sans-serif; color:#111; background:#fff; padding:6px;">

  <div style="background:#f3ecfb; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">React Browser</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">"Wants to send a cross-origin request"</div>
  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>

  <div style="background:#faf3e0; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">OPTIONS - Preflight</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">Checks server permission when required</div>
  </div>

  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>

  <div style="background:#f3ecfb; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">Backend CORS</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">Returns allowed origins,methods and headers</div>
  </div>



  <div style="text-align:center; color:#555; font-size:16px; margin:16px 0;">↓</div>


  <div style="background:#e3f4e8; border-radius:12px; padding:16px; text-align:center;">
    <div style="font-weight:700; font-size:18px;">Actual API Request</div>
    <div style="font-size:13px; color:#555; margin-top:6px;">Sent if check pass</div>
  </div>

</div>

Not every request requires a preflight. Certain simple cross-origin requests can be sent directly.

## 5. Configure CORS in Spring Boot
There are multiple ways to configure CORS.

We'll learn two approaches.
### Approach A — Using `@CrossOrigin`
This annotation allows cross-origin requests for a particular controller or handler.

Example:
```
@RestController
@RequestMapping("/api/users")
@CrossOrigin(origins = "http://localhost:5173")
public class UserController {

    // API endpoints
}
```

This permits requests from our React development origin for this controller.

Advantages:
- Easy to understand.
- Simple to implement.
- Useful for specific controllers.

Disadvantages:
- Configuration may be repeated across multiple controllers.
- Difficult to manage when the application grows.

### Approach B — Global CORS Configuration
For our project, we'll use global configuration because multiple controllers will need to communicate with React.

Create:

`config/CorsConfig.java`
```
package com.aiskillplatform.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.*;

@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {

        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(
                    CorsRegistry registry) {

                registry.addMapping("/api/**")
                    .allowedOrigins(
                        "http://localhost:5173"
                    )
                    .allowedMethods(
                        "GET",
                        "POST",
                        "PUT",
                        "PATCH",
                        "DELETE",
                        "OPTIONS"
                    )
                    .allowedHeaders("*");
            }
        };
    }
}
```

Let's understand each part.
|Configuration	|Meaning|
|---------------|-------|
|`@Configuration`	|Marks this as a configuration class|
|`@Bean`|	Registers an object in Spring's application context|
|`addCorsMappings()`|	Defines global MVC CORS rules|
|`/api/**`	|Applies rules to API routes under /api/|
|`allowedOrigins()`|	Defines permitted frontend origins|
|`allowedMethods()`|	Defines permitted HTTP methods|
|`allowedHeaders()`|	Defines permitted request headers|

Why `localhost:5173`?

Because that is the development origin we're assuming for our React Vite frontend.

If your React frontend uses another port, replace it with the actual origin.

## 6. What about Spring Security?
This is important for our project because we will introduce authentication and authorization later.

When Spring Security is enabled, configuring CORS only through `WebMvcConfigurer` may not be sufficient.

We will also need to enable CORS in the Spring Security configuration.

For example, when we introduce Spring Security:
```
@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
        .cors(Customizer.withDefaults())
        // Other security configuration later
        .build();
}
```

This requires the relevant CORS configuration to be available to Spring Security.

**For now:** We are learning the MVC configuration. We'll integrate it with our actual security setup when we reach the Security module.

## 7. Important CORS security practices
CORS configuration should be deliberate.
|Practice	|Recommendation|
|-----------|--------------|
|Development origin|	Allow your known React development origin|
|Production origin|	Allow your actual deployed frontend domain|
|Allowed methods|	Only methods your API needs|
|Allowed headers	|Only headers your application needs|
|Credentials|	Enable only when required|
|Wildcard origin|	Avoid it for production applications|

**What is `allowCredentials`?**
Sometimes our frontend needs to send cookies or browser credentials with requests.

We can configure:
```
.allowCredentials(true)
```

However, when credentials are enabled, we cannot use `*` as the allowed origin. We must specify explicit trusted origins.

Also remember: allowing an origin through CORS does not mean the user is authenticated or authorized.

## 8. How to test CORS
Let's assume:
- React: `http://localhost:5173`
- Spring Boot: `http://localhost:8080`

### Step 1 — Start Spring Boot
Run your backend application.

### Step 2 — Start React
Run:
```
npm run dev
```

### Step 3 — Make an API request
From React:
```
const response = await fetch(
    "http://localhost:8080/api/users"
);

const result = await response.json();

console.log(result);
```

### Step 4 — Inspect the browser
Open your browser developer tools:
1. Open the Network tab.
2. Trigger your API request.
3. Select the request.
4. Inspect the response headers.
5. Look for `Access-Control-Allow-Origin.`

#### Expected response header
```
Access-Control-Allow-Origin: http://localhost:5173
```

**CORS permitted**

If you get a CORS error, check:
- Is the backend running?
- Is the frontend origin correct?
- Is the endpoint covered by `/api/**`?
- Are the requested methods and headers allowed?
- Is Spring Security interfering with the CORS configuration?

Postman is useful for testing API functionality, but it does not enforce browser CORS restrictions.

## 9. Updated project folder structure
After completing this lesson, our backend structure should look like:
```
com.aiskillplatform/
│
├── config/
│   └── CorsConfig.java
│
├── controller/
│   └── UserController.java
│
├── service/
│   └── UserService.java
│
├── repository/
│   └── UserRepository.java
│
├── entity/
│   └── User.java
│
├── dto/
│   ├── request/
│   └── response/
│
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── EmailAlreadyExistsException.java
│
└── BackendApplication.java
```
