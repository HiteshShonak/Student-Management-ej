# Enterprise Java (UCS067) - Lab Log

Semester lab log tracking how our `student-management` project was built step-by-step during our Enterprise Java labs.

---

## Table of Contents

1. [Lab 1: Java and IntelliJ Setup](#lab-1-java-and-intellij-setup)
2. [Lab 2: Spring Boot Project Setup](#lab-2-spring-boot-project-setup)
3. [Lab 3: Student Model and In-Memory CRUD](#lab-3-student-model-and-in-memory-crud)
4. [Lab 4: Connecting MySQL and Spring Data JPA](#lab-4-connecting-mysql-and-spring-data-jpa)
5. [Lab 5: Search Queries, Pagination, and Sorting](#lab-5-search-queries-pagination-and-sorting)
6. [Lab 6: Course Relationship and Fixing JSON Loops](#lab-6-course-relationship-and-fixing-json-loops)
7. [Lab 7: Input Validation and Error Handling](#lab-7-input-validation-and-error-handling)
8. [Lab 8: Auto Increment Fix and Automated Tests](#lab-8-auto-increment-fix-and-automated-tests)
9. [Lab 9: Basic Authentication with Spring Security](#lab-9-basic-authentication-with-spring-security)

---

## Lab 1: Java and IntelliJ Setup

**Aim**: Set up the development environment for Enterprise Java.

**What was done**:
- Installed Oracle OpenJDK 21.0.12 and verified it with `java --version`.
- Configured `JAVA_HOME` in environment variables and added `%JAVA_HOME%\bin` to `Path`.
- Installed IntelliJ IDEA and linked it to JDK 21.

**What I Learnt**:
Setting `JAVA_HOME` right from day one avoided compiler and runtime version mismatches later in Maven and IntelliJ.

---

## Lab 2: Spring Boot Project Setup

**Aim**: Initialize the Spring Boot project, verify the server runs, and expose a smoke-test endpoint.

**What was done**:
- Created `student-management` in IntelliJ using Spring Initializr (Maven, Java 21, group `com.example.ucs067`).
- Added starter dependencies: Spring Web and Spring Boot DevTools.
- Set `server.port=8081` in `application.properties`.
- Created `HelloController.java` with `GET /hello` returning `"Hello, Spring Boot!"`.

**What I Learnt**:
Configuring `server.port` in `application.properties` lets you customize the HTTP listening port easily, and initializing a project through Spring Initializr sets up the folder structure and build configuration automatically.

---

## Lab 3: Student Model and In-Memory CRUD

**Aim**: Update the `Student` POJO for JSON binding and implement full in-memory CRUD endpoints.

**What was done**:
- Updated `Student.java` (`id`, `name`, `email`) with a default constructor, parameterized constructor, getters, and setters so Spring Boot can convert JSON payloads into objects.
- Seeded an in-memory `ArrayList<Student>` in `HelloController.java` with initial records (Rahul, Priya, Amit).
- Implemented full CRUD routes (`GET /students`, `POST /students`, `GET /students/{id}`, `PUT /students/{id}`, `DELETE /students/{id}`) using `@RequestBody`, `@PathVariable`, and `ResponseEntity` (`200 OK` / `404 Not Found`), and verified them with cURL.

**What I Learnt**:
Spring needs a no-arg constructor and setters on the POJO to bind incoming JSON in POST and PUT requests. The `ArrayList` worked well for testing all CRUD routes, but all changes disappeared on restart, making it clear why real database persistence is necessary.

---

## Lab 4: Connecting MySQL and Spring Data JPA

**Aim**: Connect MySQL and replace in-memory storage with Spring Data JPA.

**What was done**:
- Created the database in MySQL: `CREATE DATABASE studentdb;`.
- Added `spring-boot-starter-data-jpa` and `mysql-connector-j` to `pom.xml`.
- Configured datasource in `application.properties` with `ddl-auto=update` and `show-sql=true`.
- Converted `Student.java` into an entity using `@Entity`, `@Table(name = "students")`, and `@Id private int id;`.
- Created `StudentRepository` interface extending `JpaRepository<Student, Integer>`.
- Replaced the controller `ArrayList` with repository CRUD methods (`findAll`, `findById`, `save`, `deleteById`).
- Verified persistence with cURL and MySQL `SELECT * FROM students;`.

**What I Learnt**:
Spring Data JPA removes repetitive JDBC boilerplate. Setting `ddl-auto=update` let Hibernate create the table automatically, and `show-sql=true` helped me see the exact queries running in the console.

---

## Lab 5: Search Queries, Pagination, and Sorting

**Aim**: Add custom student search, handle pagination for large datasets, and sort records.

**What was done**:
- Added derived query methods to `StudentRepository`: `findByName`, `findByNameContaining`, and `findByEmail`.
- Added search endpoints in `HelloController` for exact match, partial match, and email lookups.
- Added pagination using `Pageable` (`GET /students/page?page=0&size=2`).
- Added sorting using `Sort.by("name")` (`GET /students/sort/name`).

**What I Learnt**:
Derived methods are clean because Spring turns the method name into SQL, but you have to name them carefully. Spring pagination starts at page 0 and returns useful page metadata automatically.

---

## Lab 6: Course Relationship and Fixing JSON Loops

**Aim**: Link Student and Course in a One-to-Many relationship and resolve JSON infinite recursion.

**What was done**:
- Created `Course` entity (`id`, `courseName`, `credits`).
- Mapped relationship:
  - In `Course`: `@ManyToOne` with `@JoinColumn(name = "student_id")` and `@JsonBackReference`.
  - In `Student`: `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` and `@JsonManagedReference`.
- Created `CourseRepository extends JpaRepository<Course, Integer>`.
- Added endpoints: `GET /courses` to list courses and `POST /students/{studentId}/courses` to assign courses to a student.

**What I Learnt**:
Bidirectional relationships cause Jackson to loop infinitely between student and courses, causing a `StackOverflowError`. Adding `@JsonManagedReference` on the student list and `@JsonBackReference` on the course student reference solved it cleanly.

---

## Lab 7: Input Validation and Error Handling

**Aim**: Validate incoming request data and return clean error responses instead of server crashes.

**What was done**:
- Added `spring-boot-starter-validation` to `pom.xml`.
- Added `@NotBlank` and `@Email` validation annotations to `Student.java`.
- Added `@Valid` to request bodies on POST and PUT endpoints in `HelloController`.
- Created `GlobalExceptionHandler` with `@RestControllerAdvice` to catch validation errors and return HTTP 400 Bad Request with a clear field error map:
  ```json
  {
    "name": "Student name is required",
    "email": "Please provide a valid email address"
  }
  ```

**What I Learnt**:
Validation annotations on entities do nothing without `@Valid` on the controller parameter. `@RestControllerAdvice` keeps controller code clean by replacing ugly 500 error stack traces with readable error responses.

---

## Lab 8: Auto Increment Fix and Automated Tests

**Aim**: Fix database auto-increment constraints, write automated tests, and run end-to-end verification.

**What was done**:
- Resolved MySQL constraint issue: dropped `course` foreign key, altered `students.id` to `INT NOT NULL AUTO_INCREMENT`, and re-added the foreign key constraint.
- Refactored `Student.java` to use `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
- Wrote automated tests in `StudentManagementApplicationTests.java` with JUnit 5 and MockMvc (testing context startup, `/hello`, and validation error handling).
- Verified full CRUD lifecycle with cURL (GET all, POST, GET by ID, PUT, DELETE, and 404 verification).

**What I Learnt**:
MySQL will not let you alter a primary key column if another table points to it with a foreign key: you have to drop the constraint first, alter the column, and re-add the constraint. Also, writing MockMvc tests is much faster and more reliable than manually typing cURL commands after every code change.

---

## Lab 9: Basic Authentication with Spring Security

**Aim**: Secure the REST API with Spring Security and configure HTTP Basic Authentication.

**What was done**:
- Added `spring-boot-starter-security` to `pom.xml` and verified default login using the generated console password.
- Configured fixed local credentials (`admin` / `admin123`) in `application.properties`.
- Created `SecurityConfig.java` in `config` package with a `SecurityFilterChain`: disabled CSRF for stateless cURL testing, kept `GET /hello` public (`permitAll()`), required authentication on all other endpoints, and enabled `httpBasic()`.
- Updated `StudentManagementApplicationTests.java` to include a Base64 `Authorization: Basic` header in `POST /students` validation tests, and verified `200`/`401` responses with `curl -u`.

**What I Learnt**:
Adding Spring Security automatically protects every endpoint without touching controllers or repositories. Defining a `SecurityFilterChain` lets you leave specific routes like `/hello` public while locking down `/students` and `/courses`, and reminds you to attach Basic Auth headers in automated MockMvc tests.
