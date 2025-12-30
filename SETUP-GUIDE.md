# MindFlow - Complete Setup Guide (Localhost)

## Step 1: MySQL Database Setup

### A. MySQL mein Database Banao

Apne MySQL client (phpMyAdmin, MySQL Workbench, ya command line) mein login karo aur ye command run karo:

\`\`\`sql
CREATE DATABASE mindflow_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
\`\`\`

### B. Tables Create Karo

Database select karo aur `scripts/001-create-mysql-tables.sql` file ka pura content copy karke run karo. Ye 7 tables banega:

1. users
2. task_categories
3. tasks
4. mood_entries
5. journal_entries
6. pomodoro_sessions
7. user_statistics

### C. Sample Data Add Karo (Optional)

Testing ke liye sample data chahiye to `scripts/002-seed-mysql-data.sql` run karo.

## Step 2: Environment Variables

`.env.local` file already project mein hai with these values:

\`\`\`
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=bisma
MYSQL_DATABASE=mindflow_db
\`\`\`

Agar aapka MySQL password alag hai to `.env.local` file mein change kar do.

## Step 3: Install Dependencies

Terminal mein project folder kholo aur ye command run karo:

\`\`\`bash
npm install
\`\`\`

## Step 4: Start Development Server

\`\`\`bash
npm run dev
\`\`\`

App http://localhost:3000 pe chal jayegi.

## Troubleshooting

### Error: "Database not configured"
- MySQL service running hai ya nahi check karo
- `.env.local` file sahi location pe hai ya nahi
- Database credentials sahi hain ya nahi

### Error: "Cannot connect to database"
- MySQL port 3306 available hai check karo
- Username/password correct hai verify karo
- Database `mindflow_db` exist karta hai ya nahi check karo

### Port 3000 already in use
\`\`\`bash
npm run dev -- -p 3001
\`\`\`

## Quick Test

Database working hai ya nahi test karne ke liye:

1. App kholo: http://localhost:3000
2. Tasks page pe jao
3. New task add karo
4. Agar save ho jaye to database properly connected hai
