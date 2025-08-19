# API Documentation

## APIs Served by This Project

### Endpoints

#### 1. User Authentication
- **Method**: `POST`
- **Path**: `/api/v1/auth/login`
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
      "message": "Unauthorized"
    }
    ```
- **Authentication**: None required for this endpoint.
- **Examples**:
  - Request:
    ```bash
    curl -X POST http://localhost:3000/api/v1/auth/login -H 'Content-Type: application/json' -d '{"username":"user","password":"pass"}'
    ```

#### 2. Create User
- **Method**: `POST`
- **Path**: `/api/v1/users`
- **Description**: Creates a new user.
- **Request**:
  - **Headers**: `Authorization: Bearer <token>`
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
      "message": "Bad Request"
    }
    ```
- **Authentication**: JWT required.
- **Examples**:
  - Request:
    ```bash
    curl -X POST http://localhost:3000/api/v1/users -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' -d '{"name":"John Doe","username":"johndoe","password":"securepass","roles":["user"]}'
    ```

#### 3. Create Article
- **Method**: `POST`
- **Path**: `/api/v1/articles`
- **Description**: Creates a new article.
- **Request**:
  - **Headers**: `Authorization: Bearer <token>`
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
      "message": "Bad Request"
    }
    ```
- **Authentication**: JWT required.
- **Examples**:
  - Request:
    ```bash
    curl -X POST http://localhost:3000/api/v1/articles -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' -d '{"title":"My First Article","post":"This is the content of the article."}'
    ```

### Authentication & Security
- The application uses JWT for authentication. Users must log in to receive a token, which must be included in the `Authorization` header for protected routes.
- Role-based access control is implemented using guards and decorators.

### Rate Limiting & Constraints
- Rate limiting is not explicitly mentioned in the provided code, but it can be implemented using middleware if needed.

## External API Dependencies

### Services Consumed
- **Service Name**: N/A (No external APIs were identified in the provided code)

### Integration Patterns
- The application is structured as a monolithic NestJS application, with modules for user management, authentication, and articles.

## Available Documentation
- [ACL Documentation](./docs/acl.md)
- [Middleware Documentation](./docs/middleware.md)
- [Project Structure Documentation](./docs/project-structure.md)

---

This documentation provides a comprehensive overview of the APIs served by the NestJS starter REST API project, including authentication flows, request/response formats, and examples for practical usage.