# Personal Software Development Documentation

This repository documents my software development journey, including the projects I have developed, the modifications I have made to existing projects, and the new features and technical concepts I have implemented.

The purpose of this repository is to maintain a detailed record of my actual development work, from the initial project setup to the final implementation and testing.

Rather than providing generic project descriptions, this documentation focuses on the changes made throughout development, including source code modifications, dependencies, database scripts, backend implementation, frontend components, API endpoints, configurations, commands, testing results and screenshots.

---

## Table of Contents

1. [Overview](#overview)
2. [Project 1: Angular and Spring Boot CRUD Application](#project-1-angular-and-spring-boot-crud-application)
3. [Project 2: Role-Based Authentication and Authorization System](#project-2-role-based-authentication-and-authorization-system)
4. [Technology Stack](#technology-stack)
5. [Development Documentation Commitment](#development-documentation-commitment)
6. [Testing and Verification](#testing-and-verification)
7. [Screenshots and Evidence](#screenshots-and-evidence)
8. [Learning Outcomes](#learning-outcomes)

---

## Overview

This repository contains the development documentation for two software development projects.

| Project | Description | Original Repository |
|---|---|---|
| Project 1 | Angular and Spring Boot CRUD Application | [angular-springboot-update-deleterecord](https://github.com/junhang101/angular-springboot-update-deleterecord) |
| Project 2 | Role-Based Authentication and Authorization System | [group-a-tutorial-19-security-login-junhang101](https://github.com/STIWK2124A-A261/group-a-tutorial-19-security-login-junhang101) |

Each project represents a different stage of my development experience, covering frontend and backend integration, database operations, authentication, authorization and application security.

---

## Project 1: Angular and Spring Boot CRUD Application

**Original Repository:** [angular-springboot-update-deleterecord](https://github.com/junhang101/angular-springboot-update-deleterecord)

### Project Description

This project focuses on developing a web application using Angular as the frontend framework, Spring Boot as the backend framework and PostgreSQL as the database.

The application demonstrates the integration between frontend and backend services to perform database operations through REST APIs.

### Development Documentation

This section records the modifications and improvements made to the original project.

The documentation covers:

- Original project structure and implementation.
- Frontend Angular components and services.
- Backend Java classes and REST controllers.
- Database structure and SQL modifications.
- CRUD operations and API integration.
- Dependencies and configuration changes.
- Commands used during development.
- Testing results and screenshots.

Detailed implementation records will be organised according to the actual files modified.

---

## Project 2: Role-Based Authentication and Authorization System

**Project Repository:** [group-a-tutorial-19-security-login-junhang101](https://github.com/STIWK2124A-A261/group-a-tutorial-19-security-login-junhang101)

### Project Description

This project extends my web development experience by implementing a secure authentication and authorization system using Angular, Spring Boot, PostgreSQL and JSON Web Tokens (JWT).

The system provides user registration, login, role-based access control and protected application features.

It demonstrates how authentication and authorization can be implemented across the frontend, backend and database layers.

### User Roles and Access Control

The application supports four user roles:

| Role | Main Responsibilities |
|---|---|
| SUPERADMIN | Manage administrators, users and system reports |
| ADMIN | Manage users and article content |
| REVIEWER | Review submitted articles and maintain review history |
| AUTHOR | Create, edit, submit and manage own articles |

Each role has its own dashboard and permitted application features.

### Implemented Features

#### 1. Authentication

- User registration and login.
- JWT generation and validation.
- Authenticated user information through `/auth/me`.
- Secure password storage using BCrypt.
- JWT-based session authentication.
- Logout functionality.

#### 2. Role-Based Authorization

- Four application roles.
- Backend-enforced role-based endpoint protection.
- Angular authentication guards.
- Angular role guards.
- Role-specific dashboards and navigation.
- Unauthorized requests return HTTP 403.
- Unauthenticated requests return HTTP 401.

#### 3. User Management

- Retrieve and display registered users.
- Create users with role restrictions.
- Update user information.
- Delete users with appropriate authorization.
- Search and paginate user records.
- Manage administrator accounts.
- Prevent public registration with privileged roles.

#### 4. Dashboard and Reports

- Separate dashboards for all four roles.
- SUPERADMIN system summary.
- User statistics grouped by role.
- User management reports.

#### 5. Article Management

- Authors can create and manage their own articles.
- Articles support DRAFT, SUBMITTED, UNDER_REVIEW, APPROVED and REJECTED statuses.
- Authors can submit articles for review.
- Administrators can manage article content.
- Reviewers can start reviews and submit decisions.
- Review history records previous status, new status and reviewer comments.

### Database Modifications

The project uses PostgreSQL.

The database implementation includes:

- `users` table for user information.
- `roles` table for application roles.
- A many-to-one relationship between users and roles.
- `enabled` account status.
- `articles` table for article management.
- `article_reviews` table for review history.
- Foreign key constraints and indexes.
- BCrypt password migration for existing demonstration accounts.

### Backend Implementation

The backend is developed using Spring Boot.

Key implementation areas include:

- Entity classes.
- Repository interfaces.
- Service classes.
- REST controllers.
- Request and response DTOs.
- Spring Security configuration.
- JWT authentication filter.
- JWT service.
- Custom user details service.
- Global exception handling.
- Role-based endpoint authorization.

### Frontend Implementation

The frontend is developed using Angular.

Key implementation areas include:

- Authentication service.
- Authentication interceptor.
- Authentication guard.
- Role guard.
- Login and registration pages.
- Role-specific dashboards.
- User management.
- Administrator management.
- Reports.
- Content management.
- Pending reviews.
- Review history.
- Author article management.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Angular, TypeScript, HTML, CSS |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Authentication | JSON Web Token (JWT) |
| Password Security | BCrypt |
| Authorization | Spring Security, Role-Based Access Control |
| API | REST API, HTTP |
| Build Tools | Maven, npm |
| Version Control | Git, GitHub |
| Development Tools | IntelliJ IDEA, Visual Studio Code |
| Testing | Maven Tests, Angular Build, API Testing |
| Environment | Node.js, Java |

---

## Development Documentation Commitment

An important objective of this repository is to maintain an accurate and detailed record of every meaningful development change.

For both projects, the documentation will track the following information:

| Documentation Area | Information Recorded |
|---|---|
| Project Structure | Folder structure and file organisation |
| Commands | PowerShell, Git, Maven, npm and database commands |
| Dependencies | Libraries, frameworks and dependency versions |
| SQL Scripts | Database creation, migrations, constraints and indexes |
| Java Classes | Entity, repository, service, controller, DTO and configuration changes |
| Angular Components | Components, services, guards, interceptors and routing |
| API Endpoints | HTTP methods, endpoint paths, permissions and responses |
| Security Configuration | Authentication, JWT, BCrypt and role-based authorization |
| Testing | Build results, API responses, permission tests and functional verification |
| Screenshots | Application interfaces, database records, API results and testing evidence |

**Documentation commitment:** I'll keep track of every meaningful change, including commands, dependencies, SQL scripts, Java classes, Angular components, API endpoints, security configuration, test results and screenshots, so our final README reflects the actual implementation rather than a generic template.

---

## Testing and Verification

Testing and verification are documented based on the actual development results.

For the Role-Based Authentication and Authorization System, the following areas have been tested:

- Backend Maven build and test execution.
- Angular production build.
- Database connectivity.
- User registration and login.
- JWT authentication.
- Authenticated user retrieval.
- Role-based dashboard access.
- User management permissions.
- Article creation and management.
- Reviewer workflow and review history.
- Unauthorized access and HTTP 401/403 responses.

The AUTHOR permission tests achieved 5/5 successful checks, and the author article workflow tests achieved 10/10 successful checks.

Additional testing evidence is maintained through screenshots and API testing results.

---

## Screenshots and Evidence

Screenshots are used to demonstrate actual implementation results.

Evidence may include:

- Application interfaces.
- Login and registration pages.
- Role-specific dashboards.
- Database tables and relationships.
- Backend startup and build results.
- API request and response results.
- JWT authentication.
- Password hashing verification.
- User and article management.
- Role-based access-control testing.

Screenshot references will be added to the relevant project documentation when the evidence is organised.

---

## Learning Outcomes

Through these projects, I have gained practical experience in:

1. Developing frontend applications using Angular.
2. Building backend REST APIs using Spring Boot.
3. Connecting frontend applications with backend services.
4. Designing and managing PostgreSQL databases.
5. Implementing CRUD operations.
6. Understanding authentication and authorization.
7. Implementing JWT-based authentication.
8. Securing user passwords using BCrypt.
9. Applying role-based access control using Spring Security.
10. Testing API endpoints and application permissions.
11. Using Git and GitHub to manage software development projects.
12. Maintaining technical documentation throughout the development process.

---

## Author

**Yap Jun Hang**

Personal Software Development Documentation

GitHub: [@junhang101](https://github.com/junhang101)

---

*This repository is maintained as a record of my personal software development work, implementation changes and technical learning progress.*
