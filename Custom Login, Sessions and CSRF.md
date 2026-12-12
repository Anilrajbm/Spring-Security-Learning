# Spring Security: Custom Login, Sessions and CSRF

## 1. Spring Security Filter Chain

Spring Security uses a chain of filters to process incoming HTTP requests before they reach the application controllers.

### How does it work?

1. The client sends an HTTP request.
2. The request reaches the embedded servlet container (Tomcat).
3. The request passes through the Spring Security filter chain.
4. Each filter performs its assigned security task.
5. If the request passes the required security checks, it proceeds to the application.
6. The controller processes the request and returns a response.

### Important points

- Spring Security uses multiple filters to handle security-related operations.
- Filters can handle authentication, authorization, CSRF protection, and other security tasks.
- The filter chain is an important part of Spring Security's architecture.

## 2. Default Username and Password Configuration

Spring Boot allows us to configure default authentication credentials through `application.properties`.

```properties
spring.security.user.name=navin
spring.security.user.password=telusko
```

### Explanation

- `spring.security.user.name`: Configures the default username.
- `spring.security.user.password`: Configures the default password.

Spring Boot uses these credentials for its default user when the standard auto-configuration is active.

**Note:** These credentials are for learning and testing. In real applications, avoid hardcoding passwords in configuration files or committing secrets to GitHub.

## 3. Testing with Postman

We can use Postman to send HTTP requests to a secured Spring Boot application.

When Spring Security's default HTTP Basic authentication is active:

1. Open Postman.
2. Enter the application endpoint.
3. Select the Authorization tab.
4. Choose Basic Auth.
5. Enter the configured username and password.
6. Send the request.

If authentication succeeds and the user is authorized, the application can return the requested response.

## 4. HTTP Session and Session ID

HTTP is a stateless protocol. Each HTTP request is independent by default.

However, web applications often need to maintain information about a user's interaction across multiple requests.

A **session** helps the server maintain this information.

### What is a Session ID?

A Session ID is a unique identifier associated with a server-side session.

In a typical session-based authentication flow:

1. The user sends login credentials.
2. The server authenticates the user.
3. The server creates or associates a session.
4. The client receives a session identifier, commonly through a cookie named `JSESSIONID`.
5. The browser sends that cookie with subsequent requests.
6. The server uses the session identifier to identify the associated session.

### Accessing Session ID in Spring Boot

We can use `HttpServletRequest` to access the current HTTP session.

```java
@GetMapping("/")
public String greet(HttpServletRequest request) {

    return "Welcome to Telusko. Session ID: "
            + request.getSession().getId();
}
```

### Explanation

- `HttpServletRequest`: Represents the incoming HTTP request.
- `getSession()`: Returns the current session or creates a new one if necessary.
- `getId()`: Returns the session ID.

**Important:** Calling `getSession()` can create a new session if one does not already exist.

## 5. CSRF Token

CSRF stands for **Cross-Site Request Forgery**.

It is an attack in which an attacker tricks an authenticated user's browser into sending an unwanted request to a website where the user is already logged in.

### How does a CSRF attack happen?

1. A user logs into a website.
2. The server creates an authenticated session.
3. The browser stores the session cookie.
4. The user visits a malicious website.
5. The malicious website attempts to trigger an unwanted request to the authenticated website.
6. The browser may automatically attach the session cookie.
7. Without proper CSRF protection, the server might accept the unwanted request.

### How does a CSRF token help?

A CSRF token is a secret, unpredictable value associated with the user's request or session.

The application requires the client to include the expected token when making protected requests.

The server validates the token before processing the request.

If the token is missing or invalid, the request is rejected.

### CSRF protection flow

1. The server generates or provides a CSRF token.
2. The client receives the token.
3. The client includes the token in a protected request, commonly through a request header or parameter.
4. Spring Security validates the token.
5. If validation succeeds, the request can proceed.

**Important:** The CSRF token is separate from the Session ID. They serve different purposes.

### CSRF Token and Session ID

| Session ID | CSRF Token |
|---|---|
| Identifies a server-side session. | Helps verify that a protected request is legitimate. |
| Commonly stored in a session cookie. | Commonly sent in a request header or parameter. |
| Used for session management. | Used for CSRF protection. |

## 6. SameSite Cookie Attribute

SameSite is a cookie attribute that controls when browsers send cookies with cross-site requests.

Common values:

- `Strict`: Cookies are generally sent only in same-site contexts.
- `Lax`: Allows cookies in certain cross-site navigation scenarios.
- `None`: Allows cross-site cookie sending; requires `Secure`.

SameSite can provide additional protection against CSRF attacks, but it should not automatically be treated as a replacement for CSRF token validation.

## 7. Important Takeaways

- Spring Security processes requests using a filter chain.
- Default credentials can be configured in `application.properties`.
- Postman can be used to test authenticated endpoints.
- HTTP is stateless, while sessions help maintain user state.
- `HttpServletRequest` provides access to the current HTTP session.
- A Session ID identifies a session.
- CSRF is an attack that exploits automatically sent browser credentials.
- CSRF tokens help protect applications against unauthorized cross-site requests.
- SameSite is an additional cookie security mechanism.

## 8. Interview Questions

1. What is the Spring Security Filter Chain?
2. What happens when an HTTP request enters a Spring Boot application?
3. What is the difference between authentication and authorization?
4. Why is HTTP called a stateless protocol?
5. What is an HTTP session?
6. What is a Session ID?
7. How can we retrieve a Session ID using `HttpServletRequest`?
8. What is CSRF?
9. Why do we need a CSRF token?
10. What is the difference between a Session ID and a CSRF token?
11. What is the SameSite cookie attribute?

## Learning Progress

- [x] Learned about the Spring Security Filter Chain.
- [x] Configured default username and password.
- [x] Explored authentication using Postman.
- [x] Understood HTTP sessions and Session IDs.
- [x] Learned to retrieve Session ID using `HttpServletRequest`.
- [x] Understood CSRF attacks and CSRF tokens.
- [x] Learned about SameSite cookies.

**Next:** Continue exploring custom authentication and login implementation in Spring Security.