# MindFlow App - Localhost Setup Guide

## Quick Start (3 Steps)

### Step 1: Install Dependencies
\`\`\`bash
npm install
\`\`\`

### Step 2: Setup MySQL Database

#### A. Create Database
Open your MySQL client (phpMyAdmin, MySQL Workbench, or command line) and run:
\`\`\`sql
CREATE DATABASE mindflow_db;
\`\`\`

#### B. Create Tables
Copy and paste the content from `scripts/001-create-mysql-tables.sql` into your MySQL client and execute it.

#### C. Add Sample Data (Optional)
Copy and paste the content from `scripts/002-seed-mysql-data.sql` to add demo data.

### Step 3: Configure Environment Variables

The `.env.local` file is already created with these values:
\`\`\`env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=bisma
MYSQL_DATABASE=mindflow_db
\`\`\`

**Update if needed:** If your MySQL credentials are different, edit the `.env.local` file.

### Step 4: Run the App
\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Features Available

1. **Home Page** - Beautiful landing page with stats
2. **Tasks** - Task management with categories
3. **Mood Tracker** - Daily mood logging
4. **Journal** - Private journaling
5. **Pomodoro Timer** - Focus sessions
6. **Dashboard** - Analytics and insights

---

## Troubleshooting

### Error: "Database not configured"
- Make sure `.env.local` file exists in the root directory
- Verify MySQL credentials are correct
- Ensure MySQL server is running

### Error: "Table doesn't exist"
- Run the SQL scripts from the `scripts` folder
- Make sure you're using the correct database (`mindflow_db`)

### Error: "Cannot connect to MySQL"
- Check if MySQL service is running
- Verify port 3306 is not blocked
- Test connection with: `mysql -u root -p`

### Port Already in Use
If port 3000 is busy, run on a different port:
\`\`\`bash
npm run dev -- -p 3001
\`\`\`

---

## File Structure

\`\`\`
productivitywellnessapp/
├── app/                    # Next.js app routes
│   ├── page.tsx           # Home page
│   ├── tasks/             # Tasks feature
│   ├── mood/              # Mood tracker
│   ├── journal/           # Journal
│   ├── pomodoro/          # Pomodoro timer
│   ├── dashboard/         # Analytics dashboard
│   └── api/               # API routes
├── components/            # React components
├── lib/                   # Utilities
│   └── db.ts             # MySQL connection
├── scripts/              # SQL scripts
│   ├── 001-create-mysql-tables.sql
│   └── 002-seed-mysql-data.sql
└── .env.local            # Environment variables
\`\`\`

---

## Need Help?

1. Check all files are properly extracted
2. Verify MySQL is running: `mysql --version`
3. Check the console for detailed error messages
4. Make sure all npm packages are installed

---

## Success Checklist

- [ ] MySQL installed and running
- [ ] Database `mindflow_db` created
- [ ] Tables created using script 001
- [ ] `.env.local` file exists with correct credentials
- [ ] Dependencies installed (`npm install`)
- [ ] App running on localhost:3000
- [ ] No errors in browser console

Once all checked, your app is ready to use!
