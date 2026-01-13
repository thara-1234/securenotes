# Overview

Secure Notes is a Spring Boot application that provides basic CRUD operations for managing notes in a
secure, authenticated environment.

This project is built incrementally, starting with simple note management and gradually expanding to
include security concepts and best practices.

# Features

Create a note

View all notes for the logged-in user

Update an existing note

Delete a note

# API Endpoints

POST /api/notes – Create a new note

GET /api/notes – Get all notes

PUT /api/notes/{id} – Update a note

DELETE /api/notes/{id} – Delete a note

# Tech Stack

Java

Spring Boot

Spring Data JPA

MySQL

Hibernate

# Lombok & Build Configuration

This project uses **Lombok** to reduce boilerplate code such as getters, setters, and constructors.

To ensure Lombok works correctly with **Spring Boot 4** and **Java 21**, the Maven build configuration
was updated to explicitly enable annotation processing and define the Lombok version.

### Important for Developers
If you are using **IntelliJ IDEA**:

1. Install the **Lombok Plugin**
2. Enable **Annotation Processing**
    - `Settings → Build, Execution, Deployment → Compiler → Annotation Processors`
3. Reload the Maven project and restart the IDE

If these steps are not followed, Lombok annotations (e.g. `@Data`, `@Getter`, `@Setter`) may not be
recognized by the IDE even though the project builds successfully.

# Purpose

This project demonstrates how CRUD operations work in a secure application and serves as a 
foundation for learning authentication and backend security concepts.

# Security Configuration

This application uses **Spring Security** with **HTTP Basic Authentication**.

### CSRF Configuration
CSRF protection is disabled in this project:

```java
http.csrf(AbstractHttpConfigurer::disable);