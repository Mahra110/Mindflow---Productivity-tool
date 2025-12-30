# MindFlow - Complete Backend Setup Guide

This guide explains how to set up and connect the Node.js + MySQL backend with the Next.js frontend.

## Architecture Overview

The application uses a **separate backend architecture**:
- **Frontend**: Next.js (React) running on port 3000
- **Backend**: Node.js + Express running on port 5000
- **Database**: MySQL Server

## Setup Instructions

### 1. Install MySQL Server

**On macOS (using Homebrew):**
\`\`\`bash
brew install mysql
brew services start mysql
\`\`\`

**On Windows:**
Download and install from [MySQL Downloads](https://dev.mysql.com/downloads/mysql/)

**On Linux (Ubuntu/Debian):**
\`\`\`bash
sudo apt update
sudo apt install mysql-server
sudo systemctl start mysql
\`\`\`

### 2. Create Database

\`\`\`bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE mindflow_db;

# Exit MySQL
exit;
\`\`\`

### 3. Run Database Schema Scripts

\`\`\`bash
# Navigate to your project root
cd /path/to/your/project

# Run schema creation script
mysql -u root -p mindflow_db < scripts/001_create_database_schema.sql

# Run seed data script
mysql -u root -p mindflow_db < scripts/002_seed_initial_data.sql
\`\`\`

### 4. Install Backend Dependencies

\`\`\`bash
# Navigate to backend directory
cd backend

# Install Node.js dependencies
npm install
\`\`\`

### 5. Configure Backend Environment

\`\`\`bash
# Copy environment example
cp .env.example .env

# Edit .env file with your MySQL credentials
nano .env  # or use your preferred editor
\`\`\`

Update these values in `.env`:
\`\`\`env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=bisma
MYSQL_DATABASE=mindflow_db
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
\`\`\`

### 6. Start Backend Server

\`\`\`bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
\`\`\`

You should see:
\`\`\`
✅ MySQL Database connected successfully
🚀 Server running on port 5000
📊 Environment: development
🌐 Frontend URL: http://localhost:3000
\`\`\`

### 7. Configure Frontend

\`\`\`bash
# Navigate to project root
cd ..

# Copy frontend environment example
cp .env.local.example .env.local

# Edit .env.local
nano .env.local
\`\`\`

Add this to `.env.local`:
\`\`\`env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
\`\`\`

### 8. Start Frontend

\`\`\`bash
# Install dependencies (if not already done)
npm install

# Start Next.js development server
npm run dev
\`\`\`

Your app should now be running at `http://localhost:3000`

## API Endpoints Reference

All endpoints are prefixed with `http://localhost:5000/api`

### Tasks
- `GET /tasks?userId=1` - Get all tasks
- `POST /tasks` - Create task
- `PUT /tasks/:taskId` - Update task
- `DELETE /tasks/:taskId` - Delete task

### Categories
- `GET /categories` - Get all categories
- `POST /categories` - Create category

### Moods
- `GET /moods?userId=1` - Get mood entries
- `POST /moods` - Create mood entry
- `GET /moods/stats/summary?userId=1` - Get mood stats

### Journal
- `GET /journal?userId=1` - Get journal entries
- `POST /journal` - Create journal entry
- `PUT /journal/:journalId` - Update entry
- `DELETE /journal/:journalId` - Delete entry

### Pomodoro
- `GET /pomodoro?userId=1` - Get sessions
- `POST /pomodoro` - Create session
- `PUT /pomodoro/:sessionId` - Update session
- `GET /pomodoro/stats/summary?userId=1` - Get stats

### Dashboard
- `GET /dashboard?userId=1` - Get comprehensive dashboard
- `GET /dashboard/weekly-report?userId=1` - Get weekly report

### Users
- `POST /users` - Create new user (signup)
- `GET /users/:userId` - Get user profile
- `PUT /users/:userId` - Update profile

## Testing the Backend

### Test Health Endpoint
\`\`\`bash
curl http://localhost:5000/api/health
\`\`\`

### Test Tasks Endpoint
\`\`\`bash
# Get tasks
curl http://localhost:5000/api/tasks?userId=1

# Create task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "title": "Test Task",
    "description": "Testing API",
    "priority": "high"
  }'
\`\`\`

## Troubleshooting

### Backend won't start
1. Check if MySQL is running: `mysql -u root -p`
2. Verify database exists: `SHOW DATABASES;`
3. Check `.env` file has correct credentials
4. Check if port 5000 is available: `lsof -i :5000`

### Frontend can't connect to backend
1. Verify backend is running on port 5000
2. Check `NEXT_PUBLIC_API_URL` in `.env.local`
3. Check browser console for CORS errors
4. Ensure backend CORS is configured for `http://localhost:3000`

### Database connection errors
1. Verify MySQL service is running
2. Check username/password in `.env`
3. Ensure database `mindflow_db` exists
4. Check MySQL user has proper permissions

### CORS errors
If you see CORS errors, ensure backend's `server.js` has:
\`\`\`javascript
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true
}))
\`\`\`

## Default Test User

The seed script creates a test user:
- **Username**: demo_user
- **Email**: demo@mindflow.com
- **User ID**: 1

Use `userId=1` when testing API endpoints.

## Production Deployment

### Backend Deployment
1. Set `NODE_ENV=production` in environment
2. Update `FRONTEND_URL` to your production domain
3. Use environment variables for MySQL credentials
4. Consider using a managed MySQL service (AWS RDS, PlanetScale, etc.)

### Frontend Deployment
1. Update `NEXT_PUBLIC_API_URL` to your production backend URL
2. Ensure CORS is configured for your production domain

## Database Backup

\`\`\`bash
# Backup database
mysqldump -u root -p mindflow_db > backup.sql

# Restore database
mysql -u root -p mindflow_db < backup.sql
\`\`\`

## Next Steps

1. Test all API endpoints using the examples above
2. Verify data persistence in MySQL
3. Check dashboard displays real-time data
4. Test creating/updating/deleting across all features
5. Monitor backend logs for any errors

Need help? Check the API documentation in each route file or run:
\`\`\`bash
curl http://localhost:5000
