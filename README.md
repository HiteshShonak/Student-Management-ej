# Enterprise Java Project Information

This repository contains my semester project for Enterprise Java (UCS067), built using Spring Boot, JPA/Hibernate, and MySQL.

Developed step-by-step through our lab experiments, it started with a basic setup and grew into a complete Student and Course management API featuring relational database mapping, custom searching, pagination, validation, and automated tests.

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

