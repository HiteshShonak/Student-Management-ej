# Enterprise Java Project Information

This repository contains my semester project for Enterprise Java (UCS067), built using Spring Boot, JPA/Hibernate, and MySQL.

Developed step-by-step through our lab experiments, it started with a basic setup and grew into a complete Student and Course management API featuring relational database mapping, custom searching, pagination, validation, and automated tests.

---

## Table of Contents

1. [Core Purpose and Motivation](#1-core-purpose-and-motivation)
2. [Implementation Steps](#2-implementation-steps)
3. [What I Learnt](#3-what-i-learnt)
4. [How the Data Model Works](#4-how-the-data-model-works)
5. [API Endpoints Reference](#5-api-endpoints-reference)
6. [Input Validation and Error Responses](#6-input-validation-and-error-responses)
7. [Automated Testing](#7-automated-testing)
8. [Tech Stack and Tools](#8-tech-stack-and-tools)
9. [Running the Application and Configuration](#9-running-the-application-and-configuration)

---

## 1. Core Purpose and Motivation

The goal of this project was simple: learn how a modern Java backend works by building one from scratch.

Coming from a MERN background where I built projects like [Code Afterlife](https://github.com/HiteshShonak/Code-Afterlife), [StreamWire](https://github.com/HiteshShonak/StreamWire), and [Ludo Social](https://play.google.com/store/apps/details?id=com.shonaklabs.ludosocial) on Google Play Store using Node, Express, and Prisma, I used to wonder what distinct advantages other backend ecosystems like Java or Go offer, especially when it comes to multithreading, strict type safety, ACID transaction guarantees, and enterprise scalability.

When our Enterprise Java subject came up in 5th semester, it was the perfect opportunity to dive in. Instead of just reading about Spring concepts, I used this project to get hands-on experience connecting REST endpoints to a MySQL database, validating incoming data, managing relational tables, and handling backend essentials like pagination and custom error responses.

---

## 2. Implementation Steps

The project was built step-by-step across our lab sessions, evolving from initial setup to a secured REST API backed by MySQL:

```mermaid
flowchart TD
    subgraph S1["Phase 1: Foundation"]
        direction LR
        L1["Lab 1<br/>JDK 21 & IDE Setup"] --> L2["Lab 2<br/>Spring Boot & /hello"] --> L3["Lab 3<br/>In-Memory CRUD"]
    end

    subgraph S2["Phase 2: Database & Relations"]
        direction LR
        L4["Lab 4<br/>MySQL & JPA Repo"] --> L5["Lab 5<br/>Search, Page & Sort"] --> L6["Lab 6<br/>1:N Course & JSON Fix"]
    end

    subgraph S3["Phase 3: Robustness & Security"]
        direction LR
        L7["Lab 7<br/>Validation & Advice"] --> L8["Lab 8<br/>Auto-Increment & Tests"] --> L9["Lab 9<br/>Spring Security Auth"]
    end

    S1 --> S2 --> S3
```

- **[Lab 1: Environment Setup](LABS.md#lab-1-java-and-intellij-setup)**: Configured OpenJDK 21, `JAVA_HOME`, and IntelliJ IDEA.
- **[Lab 2: Spring Boot Project Setup](LABS.md#lab-2-spring-boot-project-setup)**: Bootstrapped the application using Spring Initializr and exposed a `GET /hello` smoke-test controller.
- **[Lab 3: Data Model and In-Memory CRUD](LABS.md#lab-3-student-model-and-in-memory-crud)**: Built the `Student` model and created in-memory CRUD endpoints using an `ArrayList` and `ResponseEntity` with 404 handling.
- **[Lab 4: Persistence with MySQL and JPA](LABS.md#lab-4-connecting-mysql-and-spring-data-jpa)**: Connected MySQL (`studentdb`), mapped `Student` as a JPA entity, and replaced in-memory storage with `StudentRepository` extending `JpaRepository`.
- **[Lab 5: Custom Queries, Pagination, and Sorting](LABS.md#lab-5-search-queries-pagination-and-sorting)**: Added derived query methods (`findByNameContaining`, `findByEmail`), paginated endpoints using `Pageable`, and alphabetical sorting using `Sort`.
- **[Lab 6: Relational Mapping (1-to-N)](LABS.md#lab-6-course-relationship-and-fixing-json-loops)**: Created the `Course` entity, mapped a One-to-Many relationship, and resolved Jackson infinite JSON recursion loops with `@JsonManagedReference` and `@JsonBackReference`.
- **[Lab 7: Validation and Error Handling](LABS.md#lab-7-input-validation-and-error-handling)**: Added Jakarta Bean Validation (`@NotBlank`, `@Email`, `@Valid`) and built a `@RestControllerAdvice` (`GlobalExceptionHandler`) returning structured 400 Bad Request error maps.
- **[Lab 8: Auto-Increment Primary Keys and Automated Tests](LABS.md#lab-8-auto-increment-fix-and-automated-tests)**: Resolved MySQL foreign key constraints to make student IDs auto-generated via `IDENTITY`, and wrote automated JUnit 5 / MockMvc tests.
- **[Lab 9: API Security with Spring Security](LABS.md#lab-9-basic-authentication-with-spring-security)**: Added HTTP Basic Authentication with custom credentials, configured a `SecurityFilterChain` permitting `/hello` while authenticating student and course routes, and updated MockMvc tests to include Base64 credentials.

---

## 3. What I Learnt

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

### Securing APIs with Spring Security
Adding spring-boot-starter-security immediately locked down every route with a generated password, showing how authentication sits in front of the controller layer. By writing a SecurityFilterChain in SecurityConfig, I learned how to leave public endpoints like GET /hello open while protecting student and course routes with HTTP Basic Authentication. This also required updating our MockMvc tests to send an Authorization Basic header so automated tests verify authenticated access too.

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

## 4. How the Data Model Works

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

## 5. API Endpoints Reference

All endpoints are exposed through `HelloController`. Except for `GET /hello`, all endpoints (including Swagger UI) are protected with HTTP Basic Authentication (`admin` / `admin123`). For example, when testing with cURL, pass `-u admin:admin123`.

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

## 6. Input Validation and Error Responses

Entity fields on Student use @NotBlank and @Email annotations to stop empty names or broken emails from touching the database.

Controller endpoints use @Valid on incoming request bodies. If validation fails, GlobalExceptionHandler catches the exception and returns a clean HTTP 400 Bad Request response showing exactly which fields failed validation.

---

## 7. Automated Testing

Integration tests in StudentManagementApplicationTests use MockMvc to test API behavior without manual tool testing:
- contextLoads verifies the Spring Boot context starts without errors.
- helloEndpointReturnsMessage verifies GET /hello returns HTTP 200 without authentication.
- invalidStudentDataReturnsBadRequest sends Basic Auth credentials (admin:admin123) and checks that POST /students with invalid data triggers a 400 Bad Request and the correct error messages.

---

## 8. Tech Stack and Tools

- Language: Java 17
- Framework: Spring Boot 4.1.1 (Web MVC, DevTools)
- ORM & Database: Spring Data JPA, Hibernate, MySQL 8.x
- Validation: Jakarta Bean Validation
- Security: Spring Security (HTTP Basic Authentication)
- Testing: JUnit 5, MockMvc
- API Documentation: OpenAPI 3 / Swagger UI (springdoc-openapi)
- Build: Maven Wrapper (mvnw)

---

## 9. Running the Application and Configuration

### Prerequisites
- Java 17 or higher (Oracle OpenJDK 21 used during lab setup)
- MySQL 8.x running on localhost:3306

### Database Setup
1. Open MySQL in your terminal and create the database:
   ```sql
   CREATE DATABASE studentdb;
   ```
2. Update `src/main/resources/application.properties` if your MySQL username or password differs from the default (`root` / `1234`).

### How to Run the Application

#### Option 1: IntelliJ IDEA (Preferred)
1. Open the project in IntelliJ IDEA.
2. Open `StudentManagementApplication.java`.
3. Click the green **Run ▶** button next to `main` or in the top toolbar (or press `Shift + F10`).
4. The Run console will display the Spring Boot banner and confirm the application started on port `8081`.
5. To restart or stop the server, use the red **Stop ■** and green **Run ▶** buttons.

#### Option 2: Terminal / Command Line (Maven Wrapper)
If you prefer running from the command line:
```bash
# Windows (Command Prompt or PowerShell)
.\mvnw.cmd spring-boot:run

# macOS / Linux
./mvnw spring-boot:run
```

### Running the Automated Test Suite

- **In IntelliJ IDEA (Preferred)**: Open `StudentManagementApplicationTests.java` and click the green **Run ▶** arrow next to the class name.
- **In Terminal**:
  ```bash
  # Windows
  .\mvnw.cmd test

  # macOS / Linux
  ./mvnw test
  ```

### Default Configuration and Auth Credentials
Configured in `application.properties`:
- Server Port: `8081`
- Database URL: `jdbc:mysql://localhost:3306/studentdb`
- Hibernate: `ddl-auto=update` updates tables automatically, and `show-sql=true` logs SQL queries in the console
- Basic Auth: username `admin`, password `admin123` (required for `/students`, `/courses`, and Swagger UI; `GET /hello` remains public)