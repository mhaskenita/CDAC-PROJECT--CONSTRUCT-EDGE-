# Construction Management System - ER Diagram

## Database Schema

```mermaid
erDiagram
    USERS {
        bigint id PK
        varchar username UK
        varchar password
        varchar first_name
        varchar last_name
        varchar email UK
        varchar phone
        varchar address
        enum role
        datetime created_at
        datetime updated_at
    }

    PROJECTS {
        bigint id PK
        varchar name
        text description
        varchar location
        date start_date
        date end_date
        decimal budget
        enum status
        bigint client_id FK
        bigint project_manager_id FK
        datetime created_at
        datetime updated_at
    }

    TASKS {
        bigint id PK
        varchar title
        text description
        date due_date
        enum priority
        enum status
        int estimated_hours
        int actual_hours
        decimal cost
        bigint project_id FK
        bigint assigned_to_id FK
        bigint created_by_id FK
        datetime created_at
        datetime updated_at
    }

    MATERIALS {
        bigint id PK
        varchar name
        text description
        varchar category
        varchar unit
        int quantity
        int min_quantity
        decimal unit_price
        varchar supplier_name
        varchar supplier_contact
        bigint project_id FK
        datetime created_at
        datetime updated_at
    }

    ATTENDANCE {
        bigint id PK
        date date
        time check_in_time
        time check_out_time
        double total_hours
        enum status
        varchar notes
        bigint user_id FK
        bigint project_id FK
        datetime created_at
        datetime updated_at
    }

    USERS ||--o{ PROJECTS : "client"
    USERS ||--o{ PROJECTS : "manager"
    USERS ||--o{ TASKS : "assigned_to"
    USERS ||--o{ TASKS : "created_by"
    USERS ||--o{ ATTENDANCE : "user"
    PROJECTS ||--o{ TASKS : "project"
    PROJECTS ||--o{ MATERIALS : "project"
    PROJECTS ||--o{ ATTENDANCE : "project"
```

## Entity Relationships

### Users
- **Primary Key**: `id`
- **Unique Constraints**: `username`, `email`
- **Roles**: ADMIN, CLIENT, WORKER
- **Relationships**:
  - One-to-Many with Projects (as client)
  - One-to-Many with Projects (as project manager)
  - One-to-Many with Tasks (as assigned worker)
  - One-to-Many with Tasks (as creator)
  - One-to-Many with Attendance

### Projects
- **Primary Key**: `id`
- **Status**: PLANNING, IN_PROGRESS, ON_HOLD, COMPLETED, CANCELLED
- **Relationships**:
  - Many-to-One with Users (client)
  - Many-to-One with Users (project manager)
  - One-to-Many with Tasks
  - One-to-Many with Materials
  - One-to-Many with Attendance

### Tasks
- **Primary Key**: `id`
- **Priority**: LOW, MEDIUM, HIGH, URGENT
- **Status**: TODO, IN_PROGRESS, REVIEW, COMPLETED, CANCELLED
- **Relationships**:
  - Many-to-One with Projects
  - Many-to-One with Users (assigned to)
  - Many-to-One with Users (created by)

### Materials
- **Primary Key**: `id`
- **Categories**: Materials, Equipment, Tools, Safety, Electrical, Plumbing
- **Units**: pieces, bags, pairs, meters, liters, kg
- **Relationships**:
  - Many-to-One with Projects

### Attendance
- **Primary Key**: `id`
- **Status**: PRESENT, ABSENT, ON_LEAVE, LATE
- **Relationships**:
  - Many-to-One with Users
  - Many-to-One with Projects

## Database Features

1. **Audit Trail**: All entities have `created_at` and `updated_at` timestamps
2. **Soft Deletes**: Users can be marked as inactive rather than deleted
3. **Data Integrity**: Foreign key constraints ensure referential integrity
4. **Scalability**: Proper indexing on frequently queried fields
5. **Flexibility**: Enum types allow for easy status management

## Sample Data

The system comes pre-populated with:
- 3 users (Admin, Client, Worker)
- 2 projects (Metro Tower, Green Valley)
- 2 tasks (Foundation Work, Electrical Installation)
- 3 materials (Cement, Steel Rebar, Safety Helmets)
- 1 attendance record 