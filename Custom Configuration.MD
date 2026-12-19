# Day 03 – Spring Security Configuration

## 1. Introduction

Spring Security allows us to customize application security using the `SecurityFilterChain` interface.

We can configure authentication, authorization, CSRF protection, HTTP Basic authentication, and session management using `HttpSecurity`.

## 2. Security Configuration

### Implementation

```java
package com.telusko.part29springsecex;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .csrf(customizer -> customizer.disable())
            .authorizeHttpRequests(request ->
                request.anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .sessionManagement(session ->
                session.sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS))
            .build();
    }
}
```

## 3. Understanding the Configuration

### A. @Configuration

Indicates that the class contains Spring configuration and bean definitions.

### B. @EnableWebSecurity

Enables Spring Security's web security support.

### C. @Bean

Registers the `SecurityFilterChain` as a Spring-managed bean.

### D. CSRF Configuration

```java
.csrf(customizer -> customizer.disable())
```

Disables Cross-Site Request Forgery protection.

CSRF protection is important for applications using browser-managed authentication cookies.

Disabling it should be considered carefully and only when appropriate for the application's authentication architecture.

### E. Authorization Configuration

```java
.authorizeHttpRequests(request ->
    request.anyRequest().authenticated())
```

This configuration means:

- Every HTTP request requires authentication.
- Unauthenticated requests are rejected.
- Authorization rules can be customized to permit selected endpoints.

### F. HTTP Basic Authentication

```java
.httpBasic(Customizer.withDefaults())
```

Enables HTTP Basic Authentication.

The client sends username and password in the HTTP Authorization header.

The credentials are Base64-encoded, not encrypted by Base64 itself. HTTPS should always be used to protect credentials during transmission.

### G. Session Management

```java
.sessionManagement(session ->
    session.sessionCreationPolicy(
        SessionCreationPolicy.STATELESS))
```

Configures the application to use stateless security.

Characteristics:

- Spring Security does not use HTTP sessions to persist the SecurityContext.
- Authentication is required on each request.
- The server does not maintain login state through an HTTP session.

### H. build()

```java
.build();
```

Builds and returns the configured SecurityFilterChain.

## 4. Request Processing Flow

1. Client sends an HTTP request.
2. Request enters the Spring Security filter chain.
3. HTTP Basic authentication processes the supplied credentials.
4. Spring Security verifies the user's identity.
5. Authorization rules are evaluated.
6. If authentication and authorization succeed, the request reaches the controller.
7. The controller returns the response.

## 5. Important Concepts

| Concept | Meaning |
|---|---|
| Authentication | Verifies user identity. |
| Authorization | Determines whether the user can access a resource. |
| CSRF | Cross-Site Request Forgery. |
| HTTP Basic | Authentication using credentials in an HTTP header. |
| STATELESS | Security authentication state is not persisted using an HTTP session. |
| SecurityFilterChain | Defines the security filters and request security configuration. |

## 6. Interview Questions

1. What is SecurityFilterChain in Spring Security?
2. What is the purpose of HttpSecurity?
3. What does `anyRequest().authenticated()` mean?
4. What is HTTP Basic Authentication?
5. Is Base64 encryption?
6. What is the difference between stateful and stateless authentication?
7. What is SessionCreationPolicy.STATELESS?
8. Why do we disable CSRF in some REST API applications?
9. What happens when an unauthenticated user accesses a secured endpoint?
10. What is the purpose of the `build()` method?

## 7. Learning Progress

- [x] Learned SecurityFilterChain configuration.
- [x] Configured HTTP Basic Authentication.
- [x] Configured request authorization.
- [x] Learned how to disable CSRF protection.
- [x] Configured stateless session management.
- [x] Understood the request processing flow.

**Next:** Explore custom authentication and user management in Spring Security.