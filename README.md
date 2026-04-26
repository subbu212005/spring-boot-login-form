# Spring Boot Login Form

A simple Spring Boot app with a custom Thymeleaf login page and Spring Security authentication.

## Demo Users

| Username | Password | Role |
| --- | --- | --- |
| `user` | `password` | USER |
| `admin` | `admin123` | ADMIN |

## Run

If Maven is installed:

```powershell
mvn spring-boot:run
```

Then open:

```text
http://localhost:8080
```

The home page is protected, so Spring Security redirects unauthenticated users to `/login`.
