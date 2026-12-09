# Spring-JWT — JWT authentication and role/authority management with Spring Security

Reference implementation of stateless authentication for Spring Boot 3: users, roles and profiles, token issuing and a filter that authorizes each request by **authority**.

## What it implements

- `POST /signup`, `POST /login`, `GET /my-account`.
- JWT helper (`JwtHelper`), request filter (`JwtAuthFilter`) and `UserDetailsServiceImpl`.
- Domain: `Usuario`, `Rol`, `Perfil`, `Authority`, with CRUD under `/usuario`, `/rol`, `/perfil`.
- Authority-based rules in `WebSecurityConfig`, for example `USUARIO_VIEWER` / `USUARIO_EDITOR` and `PERFIL_VIEWER` / `PERFIL_EDITOR` guard read and write operations separately.
- `DataInitializer` seeds initial data; centralized exception handlers return consistent error responses.

## Stack

Java 17, Spring Boot 3.2.4, Spring Security 6, Spring Data JPA, PostgreSQL (H2 on the classpath), Maven wrapper.

## Run

```bash
createdb usuarioJWT          # name from application.properties
./mvnw spring-boot:run       # http://localhost:8080
```

The datasource user and password in `application.properties` are local defaults; override them with `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD`.

## Known limitations

- Reference/learning scope: no refresh tokens, token revocation or rate limiting.
- One context-load test only; no CI.
