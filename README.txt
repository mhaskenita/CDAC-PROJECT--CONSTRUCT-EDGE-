# Construction Management System - Complete Setup Guide

## 🏗️ Project Overview

This is a complete Construction Management System with:
- **Frontend**: React.js with Bootstrap (Light Orange Theme)
- **Backend**: Spring Boot with MySQL Database
- **Features**: User Management, Project Management, Task Management, Inventory Management, Attendance Tracking

## 📋 Prerequisites

### Required Software
1. **Java 17** or higher
2. **Node.js 16** or higher
3. **MySQL 8.0** or higher
4. **Maven** (for backend)
5. **Git** (optional)

### Database Setup
1. Install MySQL Server
2. Create a database user:
   ```sql
   CREATE USER 'root'@'localhost' IDENTIFIED BY 'password';
   GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost';
   FLUSH PRIVILEGES;
   ```
3. The application will automatically create the database `construction_db` on first run

## 🚀 Quick Start Guide

### Step 1: Start the Backend (Spring Boot)

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Run the Spring Boot application:**
   ```bash
   # Windows
   mvn spring-boot:run
   
   # Linux/Mac
   ./mvnw spring-boot:run
   ```

3. **Verify backend is running:**
   - Open browser and go to: `http://localhost:8080/api`
   - You should see a welcome message

### Step 2: Start the Frontend (React)

1. **Open a new terminal and navigate to project root:**
   ```bash
   cd ..  # if you're in backend directory
   ```

2. **Install dependencies (first time only):**
   ```bash
   npm install
   ```

3. **Start the React development server:**
   ```bash
   npm run dev
   ```

4. **Verify frontend is running:**
   - Open browser and go to: `http://localhost:5173`
   - You should see the Construction Management System homepage

## 🔐 Default Login Credentials

The system comes with pre-populated sample data:

### Admin User
- **Username**: `admin`
- **Password**: `admin123`
- **Role**: Administrator
- **Access**: Full system access

### Client User
- **Username**: `client1`
- **Password**: `client123`
- **Role**: Client
- **Access**: View their projects and tasks

### Worker User
- **Username**: `worker1`
- **Password**: `worker123`
- **Role**: Worker
- **Access**: View assigned tasks and mark attendance

## 📊 Sample Data Included

### Projects
1. **Metro Tower Complex** - 50-story mixed-use tower
2. **Green Valley Residences** - 200-unit residential complex

### Materials
1. **Portland Cement** - 150 bags in stock
2. **Steel Rebar 12mm** - 25 pieces (low stock)
3. **Safety Helmets** - 8 pieces (critical stock)

### Tasks
1. **Foundation Work** - In progress, assigned to worker
2. **Electrical Installation** - Pending, assigned to worker

## 🌐 API Endpoints

### Base URL: `http://localhost:8080/api`

### Users
- `GET /users` - Get all users
- `GET /users/{id}` - Get user by ID
- `POST /users` - Create new user
- `PUT /users/{id}` - Update user
- `DELETE /users/{id}` - Delete user

### Projects
- `GET /projects` - Get all projects
- `GET /projects/{id}` - Get project by ID
- `POST /projects` - Create new project
- `PUT /projects/{id}` - Update project
- `DELETE /projects/{id}` - Delete project

### Tasks
- `GET /tasks` - Get all tasks
- `GET /tasks/{id}` - Get task by ID
- `POST /tasks` - Create new task
- `PUT /tasks/{id}` - Update task
- `DELETE /tasks/{id}` - Delete task

### Materials
- `GET /materials` - Get all materials
- `GET /materials/{id}` - Get material by ID
- `POST /materials` - Create new material
- `PUT /materials/{id}` - Update material
- `DELETE /materials/{id}` - Delete material

## 🎨 Frontend Features

### Design Updates
- **Color Scheme**: Light Orange (#FF8C42) theme
- **Currency**: Indian Rupees (₹) instead of dollars
- **Working Links**: All navigation links are functional
- **Responsive Design**: Works on desktop, tablet, and mobile

### Pages
1. **Homepage** - Company overview and services
2. **Admin Dashboard** - Overview with statistics
3. **Employee Management** - CRUD operations for employees
4. **Inventory Management** - Material tracking with alerts
5. **Client Dashboard** - Project overview for clients
6. **Worker Dashboard** - Task management for workers

## 🛠️ Troubleshooting

### Common Issues

1. **Backend won't start:**
   - Check if MySQL is running
   - Verify database credentials in `application.properties`
   - Ensure Java 17+ is installed

2. **Frontend won't start:**
   - Run `npm install` first
   - Check if Node.js is installed
   - Clear browser cache

3. **Database connection error:**
   - Verify MySQL service is running
   - Check username/password in `application.properties`
   - Ensure database exists

4. **CORS errors:**
   - Backend is configured to allow requests from `http://localhost:5173`
   - Check if both frontend and backend are running

### Port Conflicts
- **Backend**: Change port in `backend/src/main/resources/application.properties`
- **Frontend**: Change port in `vite.config.js`

## 📁 Project Structure

```
construction-management-system/
├── backend/                    # Spring Boot application
│   ├── src/main/java/
│   │   └── com/construction/
│   │       ├── controller/     # REST controllers
│   │       ├── entity/         # JPA entities
│   │       ├── repository/     # Data repositories
│   │       ├── service/        # Business logic
│   │       └── config/         # Configuration
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
├── src/                        # React frontend
│   ├── components/             # Reusable components
│   ├── pages/                  # Page components
│   │   ├── admin/             # Admin pages
│   │   ├── client/            # Client pages
│   │   └── worker/            # Worker pages
│   └── App.jsx                # Main app component
├── package.json                # Frontend dependencies
├── ER_DIAGRAM.md              # Database schema
└── README.txt                 # This file
```

## 🔧 Development

### Adding New Features
1. **Backend**: Add entities, repositories, services, and controllers
2. **Frontend**: Add components and pages
3. **Database**: Update schema and sample data

### Code Style
- **Backend**: Follow Spring Boot conventions
- **Frontend**: Use functional components with hooks
- **Database**: Use proper naming conventions

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Ensure both frontend and backend are running
4. Check browser console for errors

## 🎯 Next Steps

After successful setup:
1. Explore the admin dashboard
2. Add new employees and projects
3. Manage inventory and tasks
4. Test different user roles
5. Customize the system for your needs

---

**Happy Building! 🏗️✨** 