# Task Management REST API

A beginner-friendly REST API project developed using Java and Spring Boot. This project demonstrates CRUD operations (Create, Read, Update, Delete) with MySQL database integration.

## About the Project

The Task Management REST API allows users to create, retrieve, update, and delete tasks.

Each task contains:
- ID
- Title
- Description
- Status

The application follows a layered architecture using Controller, Service, Repository, and Entity layers.

## Technologies Used

- Java 25
- Spring Boot 4.2.0
- Maven
- Spring Data JPA
- Hibernate
- MySQL
- Postman
- Eclipse IDE

## Project Structure

```text
taskmanager/
│
├── src/main/java/com/pavan/taskmanager/
│   │
│   ├── TaskmanagerApplication.java
│   │
│   ├── controller/
│   │   └── TaskController.java
│   │
│   ├── service/
│   │   └── TaskService.java
│   │
│   ├── repository/
│   │   └── TaskRepository.java
│   │
│   └── entity/
│       └── Task.java
│
├── src/main/resources/
│   └── application.properties
│
├── src/test/
│
├── pom.xml
└── README.md
```

## Features

- Create a new task.
- Retrieve all tasks.
- Retrieve a task by ID.
- Update an existing task.
- Delete a task.
- Handle tasks that do not exist using HTTP 404 responses.
- Store task information in MySQL.

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE taskmanager_db;
```

Configure `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/taskmanager_db
spring.datasource.username=root
spring.datasource.password=YOUR_LOCAL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace `YOUR_LOCAL_PASSWORD` with your local MySQL password.

**Note:** Do not upload your actual database password or other credentials to GitHub.

## How to Run the Project

### Prerequisites

- Java 25
- Maven
- MySQL Server
- Eclipse IDE or another Java IDE
- Postman

### Steps

1. Clone or download this repository.
2. Open the project in Eclipse.
3. Configure your MySQL database credentials in `application.properties`.
4. Make sure MySQL Server is running.
5. Update Maven dependencies if required.
6. Run `TaskmanagerApplication.java` as a Java Application.
7. The application starts on port `8080`.

Base URL:

```text
http://localhost:8080
```

## API Endpoints

Base endpoint:

```text
/api/tasks
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Retrieve all tasks |
| GET | `/api/tasks/{id}` | Retrieve a task by ID |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

## API Testing with Postman

### 1. Create a Task

**Method:** POST

```text
http://localhost:8080/api/tasks
```

Request Body:

```json
{
    "title": "Learn Spring Boot",
    "description": "Understand REST APIs",
    "status": "PENDING"
}
```

### 2. Retrieve All Tasks

**Method:** GET

```text
http://localhost:8080/api/tasks
```

### 3. Retrieve a Task by ID

**Method:** GET

```text
http://localhost:8080/api/tasks/1
```

### 4. Update a Task

**Method:** PUT

```text
http://localhost:8080/api/tasks/1
```

Request Body:

```json
{
    "title": "Learn Spring Boot Completely",
    "description": "Build REST APIs using Spring Boot",
    "status": "COMPLETED"
}
```

### 5. Delete a Task

**Method:** DELETE

```text
http://localhost:8080/api/tasks/1
```

Expected response: `204 No Content`

## HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 OK | Request successful |
| 201 Created | Resource created |
| 204 No Content | Resource deleted successfully |
| 404 Not Found | Requested task does not exist |
| 500 Internal Server Error | Unexpected server error |

The current POST implementation returns 200 OK by default. Returning 201 Created is a planned improvement.

## Application Architecture

```text
             POSTMAN
                |
                v
           CONTROLLER
                |
                v
             SERVICE
                |
                v
           REPOSITORY
                |
                v
          JPA / HIBERNATE
                |
                v
             MYSQL
```

### Layer Responsibilities

**Controller Layer**
- Handles incoming HTTP requests.
- Maps URLs to Java methods.
- Returns API responses.

**Service Layer**
- Contains business logic.
- Coordinates operations between controller and repository.

**Repository Layer**
- Communicates with the database.
- Uses Spring Data JPA methods.

**Entity Layer**
- Represents database tables using Java classes.

## Concepts Practised

- Spring Boot fundamentals
- REST API development
- HTTP methods and status codes
- CRUD operations
- Java classes and objects
- Constructors, getters and setters
- JPA and Hibernate
- Entity mapping
- Spring Data JPA
- JpaRepository
- Dependency Injection
- Spring Beans
- RequestBody and PathVariable
- Optional
- ResponseStatusException
- MySQL integration
- Postman API testing

## Future Improvements

- Add request validation.
- Implement DTOs (Data Transfer Objects).
- Add global exception handling.
- Return appropriate HTTP status codes.
- Implement pagination and sorting.
- Add unit and integration tests.
- Add Spring Security and authentication.
- Improve API documentation.

## Learning Outcome

This project was developed to understand how a Spring Boot backend application works, how REST APIs communicate with databases, and how data travels through the Controller, Service, Repository, and Entity layers.

It serves as a foundation for learning more advanced Java backend development concepts.
