# TaskFlow – REST API Documentation

## 1. API Overview

TaskFlow uses REST APIs to communicate between the React frontend and Node.js backend.

**Backend:** Node.js + Express.js

**Database:** MySQL

**Base URL:**

```text
http://localhost:5000/api
```

**Data Format:** JSON

## 2. Authentication APIs

Base path: `/auth`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | /auth/register | Register employee | Admin |
| POST | /auth/login | Login user | Public |
| POST | /auth/logout | Logout user | Authenticated |
| GET | /auth/me | Get logged-in user | Authenticated |

### Login Request Example

```json
{
    "email": "employee@example.com",
    "password": "password123"
}
```

### Login Response Example

```json
{
    "success": true,
    "message": "Login successful",
    "user": {
        "id": 1,
        "name": "John",
        "email": "employee@example.com",
        "role": "employee"
    }
}
```

## 3. User Management APIs

Base path: `/users`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | /users | Get all employees | Admin |
| GET | /users/:id | Get employee details | Admin |
| POST | /users | Create employee | Admin |
| PUT | /users/:id | Update employee | Admin |
| PATCH | /users/:id/status | Activate/deactivate employee | Admin |

### Create Employee Request

```json
{
    "name": "John",
    "email": "john@example.com",
    "password": "password123",
    "role": "employee"
}
```

## 4. Project Management APIs

Base path: `/projects`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | /projects | Get accessible projects | Authenticated |
| POST | /projects | Create project | Admin |
| GET | /projects/:id | Get project details | Authorized user |
| PUT | /projects/:id | Update project | Admin |
| PATCH | /projects/:id/archive | Archive project | Admin |
| POST | /projects/:id/members | Add project member | Admin |
| DELETE | /projects/:id/members/:userId | Remove project member | Admin |

### Create Project Request

```json
{
    "project_name": "TaskFlow Development",
    "description": "Development of a task management system"
}
```

## 5. Task Management APIs

Base path: `/tasks`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | /tasks | Get accessible tasks | Authenticated |
| POST | /tasks | Create task | Admin |
| GET | /tasks/:id | Get task details | Authorized user |
| PUT | /tasks/:id | Update task | Admin |
| PATCH | /tasks/:id/status | Update task status | Assignee / Admin |
| DELETE | /tasks/:id | Delete task | Admin |

### Create Task Request

```json
{
    "project_id": 1,
    "title": "Create Login Page",
    "description": "Develop the application login page",
    "assigned_to": 2,
    "priority": "high",
    "due_date": "2026-12-20"
}
```

### Update Task Status Request

```json
{
    "status": "in_progress"
}
```

## 6. Search and Filtering APIs

### Search Tasks

```text
GET /api/tasks?search=login
```

### Filter by Status

```text
GET /api/tasks?status=pending
```

### Filter by Priority

```text
GET /api/tasks?priority=high
```

### Filter by Project

```text
GET /api/tasks?project_id=1
```

### Pagination

```text
GET /api/tasks?page=1&limit=10
```

Filters can be combined.

Example:

```text
GET /api/tasks?status=pending&priority=high&page=1&limit=10
```

## 7. Dashboard APIs

Base path: `/dashboard`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | /dashboard/admin | Admin dashboard statistics | Admin |
| GET | /dashboard/employee | Employee dashboard statistics | Employee |

### Admin Dashboard Response Example

```json
{
    "success": true,
    "data": {
        "totalEmployees": 20,
        "totalProjects": 5,
        "totalTasks": 100,
        "pendingTasks": 25,
        "inProgressTasks": 35,
        "completedTasks": 40
    }
}
```

These are illustrative response values, not actual database records.

## 8. HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |

## 9. Standard API Response Format

### Success Response

```json
{
    "success": true,
    "message": "Operation successful",
    "data": {}
}
```

### Error Response

```json
{
    "success": false,
    "message": "Something went wrong"
}
```

## 10. Authentication and Authorization

- Login is publicly accessible.
- Protected endpoints require a valid authenticated session.
- JWT authentication will be implemented using secure HttpOnly cookies.
- Admin-only endpoints require the admin role.
- Employees can only access authorized projects and tasks.
- Backend middleware must validate permissions for every protected operation.

## 11. API Testing

We will use Postman to test:

- Login and logout.
- Employee creation.
- Project creation.
- Task creation.
- Task assignment.
- Task status updates.
- Search and filtering.
- Authorization errors.
- Invalid request data.

## 12. Future APIs

Additional APIs may be introduced for:

- Task comments.
- File uploads.
- Notifications.
- Task activity history.
- Email notifications.