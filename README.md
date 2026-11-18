# Enterprise Java Project Information

This repository contains my semester project for Enterprise Java (UCS067), built using Spring Boot, JPA/Hibernate, and MySQL.

Developed step-by-step through our lab experiments, it started with a basic setup and grew into a complete Student and Course management API featuring relational database mapping, custom searching, pagination, validation, and automated tests.

---

## Table of Contents

1. [Core Purpose and Motivation](#1-core-purpose-and-motivation)
2. [What I Learnt](#2-what-i-learnt)
3. [How the Data Model Works](#3-how-the-data-model-works)
4. [API Endpoints Reference](#4-api-endpoints-reference)
5. [Input Validation and Error Responses](#5-input-validation-and-error-responses)
6. [Automated Testing](#6-automated-testing)
7. [Tech Stack and Tools](#7-tech-stack-and-tools)
8. [Database Setup and Configuration](#8-database-setup-and-configuration)

---

## 1. Core Purpose and Motivation

The goal of this project was simple: learn how a modern Java backend works by building one from scratch.

Coming from a MERN background where I built projects like [Code Afterlife](https://github.com/HiteshShonak/Code-Afterlife), [StreamWire](https://github.com/HiteshShonak/StreamWire), and [Ludo Social](https://play.google.com/store/apps/details?id=com.shonaklabs.ludosocial) on Google Play Store using Node, Express, and Prisma, I used to wonder what distinct advantages other backend ecosystems like Java or Go offer, especially when it comes to multithreading, strict type safety, ACID transaction guarantees, and enterprise scalability.

When our Enterprise Java subject came up in 5th semester, it was the perfect opportunity to dive in. Instead of just reading about Spring concepts, I used this project to get hands-on experience connecting REST endpoints to a MySQL database, validating incoming data, managing relational tables, and handling backend essentials like pagination and custom error responses.

---

## 2. What I Learnt

Having used Prisma for schema modeling and queries in earlier projects, working through this project helped me understand how Spring Data JPA and Hibernate tackle persistence and architecture. Here are the main things I learnt:

### Moving from Plain Java to the Spring Ecosystem
In regular Java, we always had to use the new keyword to create objects and pass them around manually. In Spring Boot, the framework takes care of managing objects using Dependency Injection. Injecting the repository directly into the controller constructor made the code clean, organized, and much easier to test.

### How ORM and Spring Data JPA Actually Work
Connecting to a database without writing boilerplate JDBC code was a huge upgrade. By simply extending JpaRepository, we got built-in CRUD operations out of the box. Derived query methods like findByNameContaining were especially neat because Spring automatically turned the method name into a SQL LIKE query. Keeping show-sql=true enabled in application.properties helped me see the exact queries Hibernate executed in the console.

### Entity Relationships and the JSON Recursion Trap
Connecting Student and Course in a one-to-many relationship helped me understand how foreign keys work in JPA. The trickiest part was running into infinite loops when returning JSON: the student serialized the courses, which serialized the student right back. Using @JsonManagedReference on the student side and @JsonBackReference on the course side solved this completely.

### API Robustness: Validation and Centralized Error Handling
I learned that an API should never return an ugly 500 error when a user provides bad input. Adding validation annotations like @NotBlank and @Email caught missing or wrong inputs right away. Using @RestControllerAdvice in GlobalExceptionHandler allowed us to catch these validation failures and return a clear, readable 400 Bad Request response with specific error messages.

### Thinking About Scale with Pagination and Sorting
Returning every single student in one response works fine for 5 students, but would slow down with thousands. Using Pageable and Sort made it easy to fetch records in small pages (like 2 or 5 at a time) and sort alphabetically without writing custom database logic.

### Building Confidence with Automated MockMvc Tests
Instead of opening a browser or typing curl commands every time we changed the code, writing automated tests with MockMvc and JUnit let us verify endpoints instantly. Checking the HTTP status codes and JSON response bodies in code gave me confidence that new changes didn't break our working endpoints.

### Prisma vs Spring Data JPA
Coming from a TypeScript and Prisma background, comparing the two side by side highlights a few differences:

| Aspect | Prisma (Node / TypeScript) | Spring Data JPA / Hibernate (Java) |
| :--- | :--- | :--- |
| Schema Definition | Single schema.prisma file | Entity annotations (@Entity, @Table, @Id) |
| Querying | Programmatic method chains (like prisma.student.findMany) | Method names (like findByNameContaining) turned into SQL |
| Relationships | Relation fields written directly in schema | Entity references (@OneToMany, @ManyToOne) with cascading |
| JSON Recursion | Does not happen, returns plain JSON | Common issue, fixed using @JsonManagedReference and @JsonBackReference |
| Transactions | Handled via prisma.$transaction | Handled via @Transactional annotations |

---

## 3. How the Data Model Works

The project models a standard one-to-many relationship: one student can enroll in multiple courses, and each course belongs to one student.

```mermaid
erDiagram
    STUDENT ||--o{ COURSE : "1 to N (enrolls in)"
    STUDENT {
        int id PK "AUTO_INCREMENT"
        string name "NOT BLANK"
        string email "NOT BLANK, EMAIL"
        string phone "OPTIONAL"
        string website "OPTIONAL"
    }
    COURSE {
        int id PK "AUTO_INCREMENT"
        string course_name
        int credits
        int student_id FK
    }
```

### Student Entity
Mapped to the `students` table in MySQL. Each student has an auto-generated id, a validated name and email (@NotBlank and @Email), optional phone and website fields, and a list of enrolled courses.

### Course Entity
Mapped to the `course` table. Each course has an auto-generated id, a courseName, credits, and a foreign key linking back to the student.

### Handling the Bidirectional Relationship
Because both entities reference each other, Jackson would get stuck in an infinite loop serializing student -> courses -> student. 

We solved this using Jackson reference annotations:
- @JsonManagedReference on the courses list in Student (this side gets serialized into the response).
- @JsonBackReference on the student reference in Course (omitted from JSON to stop the loop).
- CascadeType.ALL and orphanRemoval=true ensure that deleting a student automatically cleans up all their associated courses.

---

## 4. API Endpoints Reference

All endpoints are exposed through `HelloController`.

### Interactive API Documentation (Swagger UI)
With the application running, open your browser to:
- **Swagger UI**: [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)
- **OpenAPI Schema**: [http://localhost:8081/v3/api-docs](http://localhost:8081/v3/api-docs)

You can click **Try it out** on any endpoint to send live JSON payloads, inspect responses, and test validation errors directly from the browser without needing Postman or cURL.

### Smoke Test Endpoints
- **`GET /hello`**: Quick sanity check returning `"Hello, Spring Boot!"`.
- **`GET /student`**: Returns a mock static student JSON object (`Rahul`, `rahul@example.com`) to test JSON serialization.

### Student CRUD Operations
- **`GET /students`**: Returns all students from the database.
- **`GET /students/{id}`**: Finds a student by ID (`200 OK` or `404 Not Found`).
- **`POST /students`**: Creates a new student with validation.
  ```json
  {
    "name": "Jane Doe",
    "email": "jane.doe@university.edu",
    "phone": "9876543210",
    "website": "https://janedoe.dev"
  }
  ```
- **`PUT /students/{id}`**: Updates an existing student's name and email (`200 OK` or `404 Not Found`).
- **`DELETE /students/{id}`**: Deletes a student by ID (`200 OK` or `404 Not Found`).

### Search, Pagination, and Sorting
- **`GET /students/search/name/{name}`**: Finds students with an exact name match.
- **`GET /students/search/name/contains/{keyword}`**: Substring search across student names.
- **`GET /students/search/email/{email}`**: Finds students registered under a specific email.
- **`GET /students/page?page=0&size=5&sort=name,asc`**: Returns paginated student records with page metadata.
- **`GET /students/sort/name`**: Returns all students sorted alphabetically by name.

### Course Operations
- **`GET /courses`**: Returns all registered courses.
- **`POST /students/{studentId}/courses`**: Adds and links a new course to a student.
  ```json
  {
    "courseName": "Enterprise Java",
    "credits": 4
  }
  ```

---

## 5. Input Validation and Error Responses

Entity fields on Student use @NotBlank and @Email annotations to stop empty names or broken emails from touching the database.

Controller endpoints use @Valid on incoming request bodies. If validation fails, GlobalExceptionHandler catches the exception and returns a clean HTTP 400 Bad Request response showing exactly which fields failed validation.

---

## 6. Automated Testing

Integration tests in StudentManagementApplicationTests use MockMvc to test API behavior without manual tool testing:
- contextLoads verifies the Spring Boot context starts without errors.
- helloEndpointReturnsMessage verifies GET /hello returns HTTP 200 with the greeting text.
- invalidStudentDataReturnsBadRequest checks that POST /students with invalid data triggers a 400 Bad Request and the correct error messages.

---

## 7. Tech Stack and Tools

- Language: Java 17
- Framework: Spring Boot 4.1.1 (Web MVC, DevTools)
- ORM & Database: Spring Data JPA, Hibernate, MySQL 8.x
- Validation: Jakarta Bean Validation
- Testing: JUnit 5, MockMvc
- API Documentation: OpenAPI 3 / Swagger UI (springdoc-openapi)
- Build: Maven Wrapper (mvnw)

---

## 8. Database Setup and Configuration

Configured in application.properties:
- Database: MySQL running on localhost:3306 with database name studentdb.
- Port: Server runs on port 8081 to avoid conflicts with default port 8080.
- Schema: ddl-auto is set to update so Hibernate automatically creates and updates tables.
- Debugging: show-sql is set to true to log Hibernate queries directly in the console.