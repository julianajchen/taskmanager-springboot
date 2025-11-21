# Task Manager (Spring Boot)

A simple REST API for managing tasks built with Spring Boot, PostegreSQL and exception handling.

## Features
- Create, read, update and delete tasks.
- Input validation and error handling

## Prerequisites
- Java 17
- Maven
- PostegreSQL

## Setup
1. Clone the repository:
  ```
  https://github.com/julianajchen/taskmanager-springboot.git
  ```
2. Configure PostegreSQL in `aplication.properties`.
3. Run:
  ```
  mvn spring-boot:run
  ```

## API Endpoints

The application provides RESTful endpoints for task management. All endpoints are prefixed with `/api/tasks`.
Use tools like Postman or curl to test them.

- **GET /api/tasks**: Retrive a list of all tasks.
  
- **GET /api/tasks/{id}**: Retrive a specific task by ID.
  
- **POST /api/tasks**: Create a new taks
  ```json
  {
    "title": "Finish project",
    "description": "Complete the Spring Boot task manager",
    "completed": false
  }  
  ```

- **PUT /api/tasks/{id}**: Update and existing tasks by ID.
    ```json
  {
    "title": "Finish project",
    "description": "Complete the Spring Boot task manager and handle exception",
    "completed": false
  }  
  ```

- **DELETE /api/tasks/{id}**: Delete a task by ID.

### Notes
- All endpoints return appropriate HTTP status codes (e.g., 200 OK, 404 Not Found, 400 Bad Request for validation errors).
- Use `Content-Type: application/json` in requests.

Author: Juliana Chen
  
