# TaskFlow – Project Requirements

## 1. Introduction

TaskFlow is a web-based task management application that helps organizations manage employees, projects, and tasks from a centralized platform.

The application provides separate access for administrators and employees.

## 2. Project Objectives

- Improve task management efficiency.
- Organize employee responsibilities.
- Track project progress.
- Simplify task assignment.
- Provide secure user access.
- Monitor task completion.

## 3. User Roles

### 3.1 Admin

The administrator has access to the following features:

- Login and logout.
- View dashboard statistics.
- Create employees.
- View all employees.
- Update employee details.
- Activate or deactivate employees.
- Create projects.
- Update and archive projects.
- Add employees to projects.
- Create tasks.
- Assign tasks to employees.
- Update and delete tasks.
- Monitor all task statuses.

### 3.2 Employee

Employees can:

- Login and logout.
- View personal dashboard.
- View assigned projects.
- View assigned tasks.
- View task descriptions.
- View task deadlines.
- Update task status.
- View task priority.
- Update personal profile.

## 4. Functional Requirements

### 4.1 Authentication Module

- User login.
- Employee registration managed by admin.
- Password hashing.
- JWT authentication.
- Secure logout.
- Protected routes.
- Role-based authorization.

### 4.2 Dashboard Module

Admin dashboard:

- Total employees.
- Total projects.
- Total tasks.
- Pending tasks.
- In-progress tasks.
- Completed tasks.
- Overdue tasks.

Employee dashboard:

- Total assigned tasks.
- Pending tasks.
- In-progress tasks.
- Completed tasks.
- Upcoming deadlines.

### 4.3 Employee Management

- Add employees.
- View employees.
- Update employee information.
- Activate and deactivate employees.
- View employee task assignments.

### 4.4 Project Management

- Create projects.
- View projects.
- Update project details.
- Archive projects.
- Assign employees to projects.
- View project tasks.

### 4.5 Task Management

- Create tasks.
- View tasks.
- Update tasks.
- Delete tasks.
- Assign tasks.
- Set task priority.
- Set due dates.
- Update task status.
- Search tasks.
- Filter tasks.

## 5. Task Status

| Status | Description |
|---|---|
| Pending | Task has not started |
| In Progress | Task is being worked on |
| Completed | Task has been completed |

## 6. Task Priority

| Priority | Description |
|---|---|
| Low | Normal priority |
| Medium | Important task |
| High | Urgent task |

## 7. Search and Filtering

Users should be able to:

- Search by task title.
- Filter by status.
- Filter by priority.
- Filter by project.
- Sort tasks by due date.
- Filter by assigned employee (Admin only).

## 8. Non-Functional Requirements

### Performance
- APIs should return responses efficiently.
- Database queries should be optimized.
- Frontend should load smoothly.

### Security
- Passwords must be hashed.
- JWT authentication must be implemented.
- Protected APIs must verify user permissions.
- SQL queries must use parameterized statements.
- Environment variables must protect credentials.

### Usability
- Responsive interface.
- Simple navigation.
- Clear error messages.
- Consistent design.

### Maintainability
- Modular folder structure.
- Reusable React components.
- Separate controllers, routes, and models.
- Centralized error handling.

## 9. Access Control

| Feature | Admin | Employee |
|---|---|---|
| Login | Yes | Yes |
| View dashboard | Yes | Yes |
| Manage employees | Yes | No |
| Manage projects | Yes | No |
| Create tasks | Yes | No |
| View assigned tasks | Yes | Yes |
| Update task status | Yes | Yes |
| Delete tasks | Yes | No |
| Manage profile | Yes | Yes |

Employees can only access tasks and projects for which they have permission.

## 10. Security Requirements

- Use bcryptjs for password hashing.
- Use JWT for authentication.
- Store authentication tokens in secure HttpOnly cookies.
- Configure CORS securely.
- Validate user inputs.
- Prevent SQL injection.
- Protect routes using middleware.
- Enforce role-based access control on the backend.
- Keep database credentials in `.env`.
- Never upload sensitive credentials to GitHub.
- Implement CSRF protection for cookie-based authentication where required.

## 11. Project Scope

### Initial Version

- Authentication.
- Employee management.
- Project management.
- Task management.
- Dashboard.
- Search and filtering.

### Future Enhancements

- Real-time notifications.
- Task comments.
- File attachments.
- Email notifications.
- Kanban board.
- Advanced analytics.

## 12. Completion Criteria

The project will be considered complete when:

- Authentication works correctly.
- Admin and employee permissions work correctly.
- CRUD operations work.
- Tasks can be assigned to employees.
- Employees can update task status.
- Search and filtering work.
- Dashboard statistics display correct data.
- Frontend and backend are integrated.
- Application is tested and deployed.