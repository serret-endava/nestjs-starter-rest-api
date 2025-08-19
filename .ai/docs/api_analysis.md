# API Documentation

## APIs Served by This Project

### Endpoints

#### 1. User Login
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
    - **Status**: `200 OK`
    - **Body**:
      ```json
      {
        "data": {
          "accessToken": "string",
          "refreshToken": "string"
        }
      }
      ```
  - **Error**:
    - **Status**: `401 Unauthorized`
    - **Body**:
      ```json
      {
        "error": "Unauthorized"
      }
      ```
- **Authentication**: None required for this endpoint.
- **Example**:
  ```bash
  curl -X POST http://localhost:3000/api/v1/auth/login -H "Content-Type: application/json" -d '{"username":"user","password":"pass"}'
  ```

#### 2. Get Current User
- **Method**: `GET`
- **Path**: `/api/v1/users/me`
- **Description**: Retrieves the current authenticated user's information.
- **Request**:
  - **Headers**: `Authorization: Bearer <token>`
- **Response**:
  - **Success**:
    - **Status**: `200 OK`
    - **Body**:
      ```json
      {
        "data": {
          "id": "string",
          "username": "string",
          "email": "string"
        }
      }
      ```
  - **Error**:
    - **Status**: `401 Unauthorized`
    - **Body**:
      ```json
      {
        "error": "Unauthorized"
      }
      ```
- **Authentication**: Requires JWT token.
- **Example**:
  ```bash
  curl -X GET http://localhost:3000/api/v1/users/me -H "Authorization: Bearer <token>"
  ```

#### 3. Create Article
- **Method**: `POST`
- **Path**: `/api/v1/articles`
- **Description**: Creates a new article.
- **Request**:
  - **Headers**: `Authorization: Bearer <token>`, `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "title": "string",
      "content": "string"
    }
    ```
- **Response**:
  - **Success**:
    - **Status**: `201 Created`
    - **Body**:
      ```json
      {
        "data": {
          "id": "string",
          "title": "string",
          "content": "string"
        }
      }
      ```
  - **Error**:
    - **Status**: `403 Forbidden`
    - **Body**:
      ```json
      {
        "error": "Forbidden"
      }
      ```
- **Authentication**: Requires JWT token.
- **Example**:
  ```bash
  curl -X POST http://localhost:3000/api/v1/articles -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"title":"My Article","content":"This is the content."}'
  ```

### Authentication & Security
- **Authentication Method**: JWT (JSON Web Token) is used for securing endpoints. Users must log in to receive a token, which must be included in the `Authorization` header for protected routes.
- **Security Considerations**: Ensure that sensitive data is not logged and that proper validation is performed on all inputs to prevent injection attacks.

### Rate Limiting & Constraints
- Rate limiting is not explicitly defined in the provided code, but it can be implemented using middleware to limit the number of requests from a single IP address.

## External API Dependencies

### Services Consumed

#### 1. User Service
- **Service Name**: User Service
- **Purpose**: Manages user-related operations such as registration and profile management.
- **Base URL/Configuration**: Internal service, no external URL defined.
- **Endpoints Used**: `/api/v1/users/me`, `/api/v1/auth/login`
- **Authentication Method**: JWT token required for accessing user-related endpoints.
- **Error Handling**: Uses standard HTTP status codes and custom error responses.
- **Retry/Circuit Breaker Configuration**: Not explicitly defined in the provided code.

### Integration Patterns
- The application uses NestJS modules to encapsulate functionality and manage dependencies. Each module (e.g., User, Auth, Article) is responsible for its own routes, controllers, and services.

## Available Documentation
- **API Specs**: Swagger documentation is available at `/swagger` endpoint after starting the application.
- **Integration Guides**: Basic usage examples are provided in the README and other markdown files in the `/docs` directory.
- **Documentation Quality**: The documentation is clear and provides examples for API usage, but could benefit from more detailed explanations of error responses and edge cases.