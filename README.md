## Spring Boot

A collection of Spring Boot projects exploring it's fundamentals, AOP, REST APIs, JPA, caching, events, testing, and asynchronous service integration.

### Overview

This repository contains multiple projects exploring different features and capabilities of the Spring Boot framework. It covers foundational Spring Boot concepts, bean configuration, aspect-oriented programming, REST API development, database integration, exception handling, testing, caching, event-driven programming, and asynchronous service interactions.

The projects demonstrate how Spring Boot simplifies application development through auto-configuration, dependency injection, application configuration, and integration with various Spring technologies.

### Topics Covered

- **Spring Boot Fundamentals:** Creating Spring Boot applications, application configuration, and bean management.
- **Bean Configuration:** Configuring beans and dependency injection in Spring Boot applications.
- **Aspect-Oriented Programming (AOP):** Exploring aspects, logging, and cross-cutting concerns using Spring AOP.
- **REST APIs:** Building REST endpoints using controllers.
- **Layered Architecture:** Organizing applications using controller, service, repository, and entity layers.
- **Spring Data JPA:** Working with entities and repositories for database interaction.
- **Exception Handling:** Handling application exceptions and implementing custom error responses.
- **Testing:** Exploring Spring Boot application tests and service-layer testing.
- **Caching:** Exploring caching in Spring Boot applications.
- **Spring Events:** Implementing event publishing, event listeners, and event-driven communication within Spring applications.
- **Asynchronous Processing:** Exploring asynchronous service execution and non-blocking application workflows.
- **External Service Integration:** Integrating with external services for hotel and rating-related data.
- **Fallback Mechanisms:** Implementing fallback services for handling failures during external service interactions.
- **Application Configuration:** Working with `application.properties` and `application.yml`.

### Projects

- **Basics:** Spring Boot fundamentals, bean configuration, and AOP examples.
- **Spring Boot Tutorial:** REST APIs, service layer, JPA repositories, custom exceptions, and testing.
- **Spring Cache – LibraryApp:** A library application exploring caching-related concepts.
- **Spring Events:** Event publishing, custom events, and listeners.
- **User-Service-Async:** User service with external hotel/rating service integration, asynchronous processing, and fallback components.

### Getting Started

#### Prerequisites

- Java JDK
- Maven
- IDE (e.g., Eclipse, IntelliJ IDEA)
- Database for projects requiring persistence

#### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/naba93980/springboot.git
   ```

2. Import the individual projects into your IDE as Maven projects.

3. Configure database connections and other application settings in the respective `application.properties` or `application.yml` files.

4. Run the Spring Boot applications using the IDE or Maven wrapper provided with the projects.

### Purpose

The purpose of this repository is to explore Spring Boot features through practical projects, understand how Spring Boot simplifies application development, and learn how to build applications using different Spring technologies and architectural approaches.