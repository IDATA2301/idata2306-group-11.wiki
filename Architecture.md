## Overview

```
Frontend (React/Vite)
  └── /api/*  ──HTTP──► Spring Boot (port 8080)
                              ├── REST Controllers
                              ├── Service Layer
                              ├── JPA Repositories
                              └── MySQL 8
```

## Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 4.0.2 |
| Build | Maven |
| Database | MySQL 8 (Spring Data JPA / Hibernate) |
| Auth | JWT (jjwt 0.12.6) + Spring Security |
| API Docs | SpringDoc OpenAPI (Swagger UI) |

## Package Structure

```
src/main/java/com/roamroute/backend/
├── controller/      # REST endpoint handlers (13 controllers)
├── service/         # Business logic
├── repository/      # Spring Data JPA repositories
├── entity/          # JPA domain models
├── dto/             # Request/response Data Transfer Objects
└── config/          # Security, CORS, JWT, OpenAPI configuration
```

## Authentication

JWT-based, stateless authentication:

1. Client calls `POST /api/auth/login` with email + password
2. Server validates credentials and returns a signed JWT
3. Client includes the token in subsequent requests: `Authorization: Bearer <token>`
4. `JwtAuthFilter` validates the token and sets the security context

Passwords are hashed with bcrypt. Password reset is handled via email (UUID token, 1-hour expiry).

## Authorization Roles

| Role | Access |
|------|--------|
| Public | Browse trips, destinations, search, contact form |
| `USER` | Place orders, manage favorites, view own bookings |
| `ADMIN` | Full CRUD on trips/destinations/flights/accommodations, manage all users and orders |
