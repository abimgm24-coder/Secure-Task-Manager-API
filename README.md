# Secure-Task-Manager-API 🔐

A task management backend system that prioritizes data security and user authentication.

## 🛡️ Security Features
- **Spring Security Integration**: Secured API endpoints from unauthorized access.
- **Basic Authentication**: Implemented login-based access for task management.
- **Role-Based Access Control**: Managed user permissions for CRUD operations.

## 🛠️ Tech Stack
- **Framework**: Spring Boot 3.x
- **Security**: Spring Security
- **Database**: H2 / MySQL
- **ORM**: Spring Data JPA

## 📂 Key Components
- `SecurityConfig.java`: Configures the authentication filters and access rules.
- `TaskController.java`: Handles secure task creation and retrieval.
- `User.java`: Stores encrypted user credentials.
