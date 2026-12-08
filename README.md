# User Center — Spring Cloud Service

The `user-center` service from a Spring Cloud microservices exercise: a Spring Boot REST service that looks up users in MySQL, with Actuator endpoints exposed for health checks and service discovery.

## Features

- `GET /user/{id}` returns a user as a DTO (`UserController` → `UserService` → `UserMapper`)
- Data access with **tk.mybatis** (`mapper-spring-boot-starter`): generic CRUD with no hand-written SQL
- **Spring Boot Actuator** with all endpoints exposed and full health details, ready to register with a service registry
- Spring Cloud and Spring Cloud Alibaba dependency management (BOMs) in `pom.xml`, as the base for adding discovery and load balancing

## Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Spring Boot 2.3, Spring Web, Actuator |
| Cloud | Spring Cloud Hoxton, Spring Cloud Alibaba 2.2 (dependency management) |
| Data | MySQL, HikariCP, tk.mybatis Mapper |
| Other | Lombok, DevTools |

## Project Structure

```
src/main/java/com/soft1851/usercenter/
├── UserCenterApplication.java
├── controller/   UserController (/user/{id})
├── service/      UserService
├── dao/          UserMapper (tk.mybatis)
└── domain/       entity/User, dto/UserDto
src/main/resources/application.yml
```

## Running Locally

1. Create a MySQL database named `user_center`.
2. Set the connection with environment variables (defaults point to localhost):

| Variable | Default |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/user_center` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | empty |

3. Start the service:

```bash
mvn spring-boot:run
```

It listens on port `8001`; try `http://localhost:8001/user/1` and `http://localhost:8001/actuator/health`.
