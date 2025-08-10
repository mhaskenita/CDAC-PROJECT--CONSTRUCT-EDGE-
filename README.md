# Construction Management System

A full-stack construction management application built with React (Frontend) and Spring Boot (Backend).

## 🏗️ Project Structure

```
my-app/
├── src/                    # React Frontend
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components
│   ├── utils/             # Utilities (API service)
│   └── ...
├── backend/               # Spring Boot Backend
│   ├── src/main/java/     # Java source code
│   ├── src/main/resources/ # Configuration files
│   └── pom.xml           # Maven dependencies
└── ...
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v16 or higher)
- **Java** (JDK 21)
- **MySQL** (v8.0 or higher)
- **Maven** (v3.6 or higher)

### 1. Database Setup

1. Start MySQL server
2. Create database (or it will be auto-created):
   ```sql
   CREATE DATABASE construction_edge;
   ```
3. Update database credentials in `backend/src/main/resources/application.properties` if needed

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies and run
mvn spring-boot:run
```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will start on `http://localhost:3000`

## 🔧 Configuration

### Backend Configuration

Key settings in `backend/src/main/resources/application.properties`:

```properties
# Server port
server.port=8080

# Database connection
spring.datasource.url=jdbc:mysql://localhost:3306/construction_edge
spring.datasource.username=root
spring.datasource.password=password

# CORS settings
spring.web.cors.allowed-origins=*
spring.web.cors.allowed-methods=GET,POST,PUT,DELETE,OPTIONS
```

### Frontend Configuration

API base URL is configured in `src/utils/api.js`:
```javascript
const API_BASE_URL = "http://localhost:8080/api"
```

## 🛠️ CORS Issues - SOLVED

The following CORS issues have been resolved:

1. **Updated SecurityConfig.java**: Added proper CORS configuration with `@EnableWebSecurity`
2. **Updated CorsConfig.java**: Changed from `allowedOrigins` to `allowedOriginPatterns("*")`
3. **Fixed API endpoints**: Aligned frontend API calls with backend controller mappings
4. **Added proper headers**: Included all necessary CORS headers and preflight support

## 📡 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Users
- `GET /api/users` - Get all users
- `POST /api/users` - Create user
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user

### Projects
- `GET /api/projects` - Get all projects
- `POST /api/projects` - Create project
- `PUT /api/projects/{id}` - Update project
- `DELETE /api/projects/{id}` - Delete project

### Inventory
- `GET /api/inventory` - Get inventory items
- `POST /api/inventory` - Create inventory item
- `PUT /api/inventory/{id}` - Update inventory item

## 🔍 Troubleshooting

### Common Issues

1. **CORS Errors**: 
   - Ensure backend is running on port 8080
   - Check that CORS configuration is properly loaded
   - Verify frontend is making requests to correct URL

2. **Database Connection**:
   - Ensure MySQL is running
   - Check database credentials in `application.properties`
   - Verify database `construction_edge` exists

3. **Port Conflicts**:
   - Backend: Change `server.port` in `application.properties`
   - Frontend: Change port in `vite.config.js`

### Debug Mode

Enable debug logging by adding to `application.properties`:
```properties
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate.SQL=DEBUG
```

## 🏃‍♂️ Running the Application

### Development Mode

1. **Start Backend**:
   ```bash
   cd backend
   mvn spring-boot:run
   ```

2. **Start Frontend** (in new terminal):
   ```bash
   npm run dev
   ```

3. **Access Application**:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8080/api

### Production Build

1. **Build Frontend**:
   ```bash
   npm run build
   ```

2. **Build Backend**:
   ```bash
   cd backend
   mvn clean package
   ```

## 📝 Features

- **User Authentication**: Login/Logout with role-based access
- **User Management**: CRUD operations for users
- **Project Management**: Create and manage construction projects
- **Inventory Management**: Track construction materials and equipment
- **Role-based Dashboard**: Different interfaces for Admin, Client, and Worker
- **Responsive Design**: Works on desktop and mobile devices

## 🛡️ Security

- CORS properly configured for development
- Spring Security enabled with CSRF disabled for API access
- Role-based access control implemented
- Input validation on both frontend and backend

## 📞 Support

If you encounter any issues:

1. Check the console logs for error messages
2. Verify all services are running on correct ports
3. Ensure database connection is working
4. Check CORS configuration if getting cross-origin errors

The application is now fully configured and ready to run without CORS issues!
