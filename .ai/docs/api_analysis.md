# API Documentation

## APIs Served by This Project

### Endpoints

#### 1. Authentication
- **Method and Path**: `POST /api/v1/auth/login`
- **Description**: Authenticates a user and returns a JWT token.
- **Request**:
  - **Headers**: `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "username": "string",
      "password": "string"
    }
    ```
- **Response**:
  - **Success**:
    ```json
    {
      "accessToken": "string",
      "refreshToken": "string"
    }
    ```
  - **Error**:
    ```json
    {
      "statusCode": 401,
      "message": "Unauthorized",
      "error": "Unauthorized"
    }
    ```
- **Authentication**: None required for this endpoint.
- **Examples**:
  - **Request**:
    ```bash
    curl -X POST http://localhost:3000/api/v1/auth/login -H 'Content-Type: application/json' -d '{"username":"user","password":"pass"}'
    ```

#### 2. User Management
- **Method and Path**: `POST /api/v1/users`
- **Description**: Creates a new user.
- **Request**:
  - **Headers**: `Content-Type: application/json`, `Authorization: Bearer <token>`
  - **Body**:
    ```json
    {
      "name": "string",
      "username": "string",
      "password": "string",
      "roles": ["string"]
    }
    ```
- **Response**:
  - **Success**:
    ```json
    {
      "id": "string",
      "name": "string",
      "username": "string"
    }
    ```
  - **Error**:
    ```json
    {
      "statusCode": 400,
      "message": "Bad Request",
      "error": "Validation Error"
    }
    ```
- **Authentication**: JWT required.
- **Examples**:
  - **Request**:
    ```bash
    curl -X POST http://localhost:3000/api/v1/users -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' -d '{"name":"John Doe","username":"johndoe","password":"securepass","roles":["user"]}'
    ```

#### 3. Article Management
- **Method and Path**: `POST /api/v1/articles`
- **Description**: Creates a new article.
- **Request**:
  - **Headers**: `Content-Type: application/json`, `Authorization: Bearer <token>`
  - **Body**:
    ```json
    {
      "title": "string",
      "post": "string"
    }
    ```
- **Response**:
  - **Success**:
    ```json
    {
      "id": "string",
      "title": "string",
      "post": "string"
    }
    ```
  - **Error**:
    ```json
    {
      "statusCode": 400,
      "message": "Bad Request",
      "error": "Validation Error"
    }
    ```
- **Authentication**: JWT required.
- **Examples**:
  - **Request**:
    ```bash
    curl -X POST http://localhost:3000/api/v1/articles -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' -d '{"title":"My First Article","post":"This is the content of the article."}'
    ```

### Authentication & Security
- The application uses JWT for authentication. Users must log in to receive a token, which must be included in the `Authorization` header for protected routes.
- The `JwtAuthGuard` is used to protect routes that require authentication.

### Rate Limiting & Constraints
- Rate limiting is not explicitly defined in the provided code. Consider implementing a rate limiting middleware to prevent abuse of the API.

## External API Dependencies

### Services Consumed

#### 1. User Authentication Service
- **Service Name & Purpose**: Internal service for user authentication and management.
- **Base URL/Configuration**: N/A (internal service)
- **Endpoints Used**: `/api/v1/auth/login`, `/api/v1/users`
- **Authentication Method**: JWT
- **Error Handling**: Uses `BaseApiException` for structured error responses.
- **Retry/Circuit Breaker Configuration**: Not implemented in the provided code.

### Integration Patterns
- The application uses NestJS modules to encapsulate functionality, with controllers handling HTTP requests and services containing business logic.
- Middleware is used for logging and request ID generation, enhancing traceability in a microservice environment.

## Available Documentation
- [ACL Documentation](./docs/acl.md)
- [Middleware Documentation](./docs/middleware.md)
- [Project Structure Documentation](./docs/project-structure.md)

The documentation quality is adequate, providing insights into the architecture and middleware usage, but could benefit from more detailed API specifications and examples.