# TaskFlow – Database Design

## 1. Database Information

**Database Name:** taskflow_db

**Database:** MySQL

**Database Driver:** mysql2

The database stores user information, projects, project members, and tasks.

## 2. Database Tables

The initial database contains four tables:

1. users
2. projects
3. project_members
4. tasks

## 3. Users Table

**Table Name:** users

Stores administrator and employee information.

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| role | ENUM | admin / employee |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Auto Update |

## 4. Projects Table

**Table Name:** projects

Stores project information.

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| project_name | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| created_by | INT | Foreign Key → users.id |
| status | ENUM | active / archived |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Auto Update |

## 5. Project Members Table

**Table Name:** project_members

Connects employees with projects.

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| project_id | INT | Foreign Key → projects.id |
| user_id | INT | Foreign Key → users.id |
| joined_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Unique Constraint:** project_id + user_id

This prevents the same employee from being added to the same project more than once.

## 6. Tasks Table

**Table Name:** tasks

Stores task information.

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| project_id | INT | Foreign Key → projects.id |
| title | VARCHAR(200) | NOT NULL |
| description | TEXT | NULL |
| assigned_to | INT | Foreign Key → users.id |
| created_by | INT | Foreign Key → users.id |
| status | ENUM | pending / in_progress / completed |
| priority | ENUM | low / medium / high |
| due_date | DATE | NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Auto Update |

## 7. Database Relationships

### Users and Projects

One user can create multiple projects.

Relationship: One-to-Many.

### Projects and Project Members

One project can have multiple members.

Relationship: One-to-Many.

### Users and Project Members

One employee can join multiple projects.

Relationship: One-to-Many.

### Projects and Tasks

One project can contain multiple tasks.

Relationship: One-to-Many.

### Users and Tasks

One employee can be assigned multiple tasks.

Relationship: One-to-Many.

One user can also create multiple tasks.

Relationship: One-to-Many.

## 8. Relationship Diagram

```text
                  USERS
                    |
          +---------+---------+
          |                   |
          v                   v
       PROJECTS             TASKS
          |                   |
          v                   |
    PROJECT_MEMBERS            |
          |                   |
          v                   |
        USERS <----------------+
```

Additional relationships:

- projects.created_by → users.id
- tasks.project_id → projects.id
- tasks.assigned_to → users.id
- tasks.created_by → users.id
- project_members.project_id → projects.id
- project_members.user_id → users.id

## 9. SQL Database Creation

```sql
CREATE DATABASE taskflow_db;

USE taskflow_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'employee')
        NOT NULL DEFAULT 'employee',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE projects (
    id INT AUTO_INCREMENT PRIMARY KEY,
    project_name VARCHAR(150) NOT NULL,
    description TEXT,
    created_by INT NOT NULL,
    status ENUM('active', 'archived')
        DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (created_by)
        REFERENCES users(id)
);

CREATE TABLE project_members (
    id INT AUTO_INCREMENT PRIMARY KEY,
    project_id INT NOT NULL,
    user_id INT NOT NULL,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE KEY unique_project_member (project_id, user_id),

    FOREIGN KEY (project_id)
        REFERENCES projects(id) ON DELETE CASCADE,

    FOREIGN KEY (user_id)
        REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    project_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    assigned_to INT NULL,
    created_by INT NOT NULL,
    status ENUM('pending', 'in_progress', 'completed')
        DEFAULT 'pending',
    priority ENUM('low', 'medium', 'high')
        DEFAULT 'medium',
    due_date DATE NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (project_id)
        REFERENCES projects(id),

    FOREIGN KEY (assigned_to)
        REFERENCES users(id) ON DELETE SET NULL,

    FOREIGN KEY (created_by)
        REFERENCES users(id),

    INDEX idx_task_status (status),
    INDEX idx_task_priority (priority),
    INDEX idx_task_assigned_to (assigned_to),
    INDEX idx_task_project (project_id)
);
```

## 10. Database Security

- Never store plain-text passwords.
- Use bcryptjs password hashing.
- Use parameterized SQL queries.
- Validate foreign-key relationships.
- Prevent unauthorized database operations through backend authorization.
- Protect database credentials using environment variables.

## 11. Future Database Enhancements

Additional tables may be introduced for:

- task_comments
- task_attachments
- notifications
- task_activity_logs

These will be added only when their features are implemented.