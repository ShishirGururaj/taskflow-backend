# TaskForge

A RESTful task management backend built with **Node.js, Express, MongoDB, and JWT-based authentication**.

The project provides user registration and authentication alongside protected task management APIs. Each authenticated user can create, view, update, and delete their own tasks, while administrators have additional authorization to delete tasks belonging to other users.

The application follows a modular backend structure that separates routing, controllers, middleware, database configuration, and MongoDB models.

---

## Features

### User Authentication

The backend provides:

* User registration
* User login
* Password hashing with `bcryptjs`
* JWT-based authentication
* Protected task routes
* Token expiration after 1 hour

Passwords are hashed before being stored in MongoDB.

---

### Role-Based Authorization

Users have one of two roles:

* `USER`
* `ADMIN`

The role is included in the JWT payload during authentication.

The task deletion logic allows:

* Regular users to delete their own tasks
* Administrators to delete tasks regardless of ownership

The project also includes reusable role-based authorization middleware for restricting routes based on a user's role.

---

### Task Management

Authenticated users can perform CRUD operations on their tasks.

Supported operations include:

* Create a task
* Retrieve personal tasks
* Update a task
* Delete a task

Tasks contain:

* Title
* Description
* Status
* User ownership
* Creation timestamp
* Last update timestamp

---

### Task Status Management

Tasks support three statuses:

```text
OPEN
IN_PROGRESS
DONE
```

New tasks default to:

```text
OPEN
```

---

### User-Specific Task Access

Tasks are associated with the authenticated user who created them.

When retrieving tasks, the API only returns tasks belonging to the current user.

When updating a task, ownership is verified before allowing the operation.

When deleting a task, ownership is verified unless the authenticated user has the `ADMIN` role.

---

## Technology Stack

| Technology      | Purpose                            |
| --------------- | ---------------------------------- |
| Node.js         | JavaScript runtime                 |
| Express         | REST API framework                 |
| MongoDB         | Database                           |
| Mongoose        | MongoDB object modeling            |
| JSON Web Tokens | Authentication                     |
| bcryptjs        | Password hashing                   |
| CORS            | Cross-origin request handling      |
| dotenv          | Environment variable configuration |
| Nodemon         | Development server auto-restart    |

---

## Architecture

The project follows a modular Express application structure.

```text
                         ┌──────────────────┐
                         │     API Client   │
                         │                  │
                         │ Postman / Web App│
                         └────────┬─────────┘
                                  │
                                  │ HTTP / JSON
                                  ▼
                         ┌──────────────────┐
                         │  Express Routes  │
                         │                  │
                         │ /api/auth        │
                         │ /api/tasks       │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   Middleware     │
                         │                  │
                         │ JWT Authentication│
                         │ Role Authorization│
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   Controllers    │
                         │                  │
                         │ Auth Controller  │
                         │ Task Controller  │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │     Mongoose     │
                         │      Models      │
                         │                  │
                         │ User             │
                         │ Task             │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │     MongoDB      │
                         └──────────────────┘
```

---

## Project Structure

```text
taskflow-backend/
├── README.md
├── package.json
├── package-lock.json
│
└── src/
    ├── app.js
    ├── server.js
    │
    ├── config/
    │   └── db.js
    │
    ├── controllers/
    │   ├── auth.controller.js
    │   └── task.controller.js
    │
    ├── middleware/
    │   ├── auth.middleware.js
    │   └── role.middleware.js
    │
    ├── models/
    │   ├── Task.js
    │   └── User.js
    │
    └── routes/
        ├── auth.routes.js
        └── task.routes.js
```

### `src/app.js`

Configures the Express application.

Responsibilities include:

* Creating the Express application
* Enabling CORS
* Enabling JSON request parsing
* Registering authentication routes
* Registering task routes

---

### `src/server.js`

Acts as the application entry point.

Responsibilities include:

* Loading environment variables
* Connecting to MongoDB
* Starting the HTTP server
* Configuring the application port

The default port is:

```text
5000
```

---

### `src/config/db.js`

Contains the MongoDB connection logic using Mongoose.

The connection URI is read from:

```text
MONGO_URI
```

---

### `src/controllers/`

Contains the application's business logic.

#### `auth.controller.js`

Handles:

* User registration
* Password hashing
* User login
* Password verification
* JWT generation

#### `task.controller.js`

Handles:

* Task creation
* Task retrieval
* Task updates
* Task deletion
* Task ownership validation

---

### `src/middleware/`

Contains reusable request-processing middleware.

#### `auth.middleware.js`

Protects authenticated routes by:

1. Reading the `Authorization` header.
2. Extracting the JWT.
3. Verifying the token using `JWT_SECRET`.
4. Decoding the user information.
5. Attaching the decoded user to `req.user`.

Requests without a valid token are rejected with an HTTP `401 Unauthorized` response.

#### `role.middleware.js`

Provides reusable role-based authorization.

The middleware accepts a required role and checks the authenticated user's role before allowing the request to continue.

For example:

```javascript
role("ADMIN")
```

would restrict access to users with the `ADMIN` role.

---

### `src/models/`

Contains the Mongoose schemas used by the application.

#### `User`

Represents an application user.

Fields include:

```text
name
email
password
role
```

Roles are restricted to:

```text
USER
ADMIN
```

New users default to:

```text
USER
```

---

#### `Task`

Represents a task belonging to a user.

Fields include:

```text
title
description
status
userId
createdAt
updatedAt
```

The `userId` field references the associated `User` document.

Task statuses are restricted to:

```text
OPEN
IN_PROGRESS
DONE
```

New tasks default to:

```text
OPEN
```

Timestamps are automatically maintained by Mongoose.

---

## API Reference

The API is divided into two route groups:

```text
/api/auth
/api/tasks
```

---

## Authentication API

### Register a User

```http
POST /api/auth/register
```

Creates a new user account.

#### Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "your-password"
}
```

#### Success Response

```json
{
  "message": "User registered"
}
```

The password is hashed before the user is stored in MongoDB.

---

### Login

```http
POST /api/auth/login
```

Authenticates an existing user.

#### Request Body

```json
{
  "email": "john@example.com",
  "password": "your-password"
}
```

#### Success Response

```json
{
  "token": "<JWT_TOKEN>"
}
```

The JWT contains:

* User ID
* User role

The token expires after:

```text
1 hour
```

---

## Task API

All task endpoints require JWT authentication.

The token should be supplied using the HTTP `Authorization` header:

```http
Authorization: Bearer <JWT_TOKEN>
```

---

### Create a Task

```http
POST /api/tasks
```

Creates a new task for the authenticated user.

#### Example Request

```json
{
  "title": "Complete project documentation",
  "description": "Write the README and API documentation",
  "status": "OPEN"
}
```

The authenticated user's ID is automatically assigned as the task owner.

---

### Get User Tasks

```http
GET /api/tasks
```

Returns the tasks belonging to the authenticated user.

The endpoint does not return tasks belonging to other users.

---

### Update a Task

```http
PUT /api/tasks/:id
```

Updates an existing task.

The authenticated user must own the task to update it.

#### Example

```http
PUT /api/tasks/65f123456789abcdef123456
```

#### Example Request Body

```json
{
  "title": "Complete project documentation",
  "description": "README and API documentation completed",
  "status": "DONE"
}
```

If the task does not exist, the API returns:

```http
404 Not Found
```

If the authenticated user does not own the task, the API returns:

```http
403 Forbidden
```

---

### Delete a Task

```http
DELETE /api/tasks/:id
```

Deletes a task.

A regular user can delete only their own task.

An administrator can delete a task regardless of ownership.

If the task does not exist:

```http
404 Not Found
```

If the user is not authorized:

```http
403 Forbidden
```

#### Success Response

```json
{
  "message": "Task deleted"
}
```

---

## Authentication Flow

```text
                 User
                   │
                   ▼
           Register Account
                   │
                   ▼
          Password Hashed
                   │
                   ▼
            MongoDB User
                   │
                   ▼
              Login
                   │
                   ▼
         Verify Password
                   │
                   ▼
          Generate JWT
                   │
                   ▼
       Client Stores Token
                   │
                   ▼
    Authorization: Bearer <JWT>
                   │
                   ▼
        Authentication Middleware
                   │
                   ▼
           Decode JWT
                   │
                   ▼
             req.user
                   │
                   ▼
          Protected API Route
```

---

## Authorization Model

The application uses ownership-based authorization for task operations.

```text
                 Authenticated User
                         │
                         ▼
                   Access Task
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
         Own Task                Other User's Task
             │                       │
             ▼                       ▼
      Update / Delete             Update → Denied
                                  Delete → Allowed
                                      │
                                      ▼
                                If ADMIN role
```

In the current implementation:

* All authenticated users can create tasks.
* Users can retrieve their own tasks.
* Users can update only their own tasks.
* Users can delete their own tasks.
* Administrators can delete tasks owned by other users.

---

## Environment Variables

Create a `.env` file in the project root.

```env
MONGO_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your-secret-key
PORT=5000
```

### Variables

| Variable     | Description                         | Required |
| ------------ | ----------------------------------- | -------- |
| `MONGO_URI`  | MongoDB connection string           | Yes      |
| `JWT_SECRET` | Secret used to sign and verify JWTs | Yes      |
| `PORT`       | HTTP server port                    | No       |

If `PORT` is not specified, the application defaults to:

```text
5000
```

> Never commit real secrets or production database credentials to source control.

---

## Installation

### Prerequisites

Install:

* Node.js
* npm
* MongoDB

A local MongoDB installation or a MongoDB-compatible hosted database can be used.

---

### 1. Clone the Repository

```bash
git clone <repository-url>
cd taskflow-backend
```

---

### 2. Install Dependencies

```bash
npm install
```

---

### 3. Configure Environment Variables

Create a `.env` file:

```env
MONGO_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your-secret-key
PORT=5000
```

---

### 4. Start the Development Server

```bash
npm run dev
```

The development script uses Nodemon to automatically restart the server when source files change.

---

### 5. Start the Production Server

```bash
npm start
```

The server will start on:

```text
http://localhost:5000
```

---

## Available NPM Scripts

| Command       | Description                     |
| ------------- | ------------------------------- |
| `npm start`   | Starts the server using Node.js |
| `npm run dev` | Starts the server using Nodemon |
| `npm test`    | Placeholder test script         |

The project currently does not include an automated test suite.

---

## Example API Workflow

A typical client workflow looks like:

```text
1. Register
   POST /api/auth/register
          │
          ▼
2. Login
   POST /api/auth/login
          │
          ▼
3. Receive JWT
          │
          ▼
4. Send JWT with requests
   Authorization: Bearer <token>
          │
          ▼
5. Create Task
   POST /api/tasks
          │
          ▼
6. View Tasks
   GET /api/tasks
          │
          ▼
7. Update Task
   PUT /api/tasks/:id
          │
          ▼
8. Delete Task
   DELETE /api/tasks/:id
```

---

## Error Responses

The API uses HTTP status codes to communicate common request outcomes.

| Status | Meaning                                  |
| ------ | ---------------------------------------- |
| `201`  | Resource successfully created            |
| `200`  | Request successfully completed           |
| `400`  | Invalid request or credentials           |
| `401`  | Authentication required or token invalid |
| `403`  | User is not authorized                   |
| `404`  | Requested task not found                 |

Example:

```json
{
  "message": "Invalid credentials"
}
```

---

## Security Considerations

The project implements several foundational security practices:

* Password hashing using `bcryptjs`
* JWT-based authentication
* Protected task routes
* Token expiration
* User ownership checks
* Role-based authorization logic

For production deployment, additional security measures would be recommended, including:

* Strong JWT secret management
* Input validation
* Request schema validation
* Rate limiting
* HTTPS
* Secure CORS configuration
* Refresh token strategy
* Centralized error handling
* Security headers
* Improved authentication error handling
* Automated security testing

---

## Current Limitations

The current implementation is intentionally lightweight and has several areas that could be expanded:

* No automated test suite is currently included.
* No request validation library is used.
* No centralized Express error-handling middleware is implemented.
* The role middleware is implemented as a reusable component but is not currently attached to the task routes.
* There is no refresh-token mechanism.
* There is no password reset functionality.
* There is no email verification.
* There is no pagination for task retrieval.
* There is no task filtering or sorting API.
* There is no task sharing or collaboration functionality.
* There is no task assignment between users.
* There is no API documentation generated through Swagger/OpenAPI.

---

## Potential Improvements

Future iterations could introduce:

### API

* Request validation with Joi, Zod, or similar libraries
* Pagination and filtering
* Task search
* Task sorting
* API versioning
* Swagger/OpenAPI documentation

### Authentication

* Refresh tokens
* Password reset
* Email verification
* Account lockout policies
* Improved role-based access control

### Task Management

* Task priorities
* Due dates
* Categories and tags
* Task assignments
* Shared tasks
* Comments
* Activity history

### Infrastructure

* Automated testing
* CI/CD pipelines
* Docker support
* Production logging
* Monitoring
* Rate limiting

---

## Project Context

**Project:** TaskFlow Backend
**Development Period:** January–February 2026
**Application Type:** RESTful Task Management Backend
**Runtime:** Node.js
**Framework:** Express
**Database:** MongoDB
**Authentication:** JWT
**ORM/ODM:** Mongoose

The project was developed as a backend-focused application to practice building a modular REST API with authentication, authorization, database persistence, and protected resource access.
