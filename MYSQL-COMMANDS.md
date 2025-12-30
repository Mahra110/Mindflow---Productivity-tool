# MySQL Setup Commands

## Option 1: Using MySQL Command Line

\`\`\`bash
# Login to MySQL
mysql -u root -p
# Enter password: bisma

# Create database
CREATE DATABASE mindflow_db;

# Use the database
USE mindflow_db;

# Run the schema file
source /path/to/scripts/001-create-mysql-tables.sql

# Run the seed file (optional)
source /path/to/scripts/002-seed-mysql-data.sql

# Verify tables were created
SHOW TABLES;

# Exit MySQL
EXIT;
\`\`\`

## Option 2: Using phpMyAdmin

1. Open phpMyAdmin in browser (usually http://localhost/phpmyadmin)
2. Click "New" to create a database
3. Name it `mindflow_db` and select `utf8mb4_unicode_ci` collation
4. Click "SQL" tab
5. Copy entire content from `scripts/001-create-mysql-tables.sql`
6. Paste and click "Go"
7. Repeat for `scripts/002-seed-mysql-data.sql` (optional)

## Option 3: Using MySQL Workbench

1. Open MySQL Workbench
2. Connect to your local MySQL server
3. Click "Create New Schema" button
4. Name: `mindflow_db`, Charset: `utf8mb4`, Collation: `utf8mb4_unicode_ci`
5. Open the schema
6. Click "File" > "Run SQL Script"
7. Select `scripts/001-create-mysql-tables.sql`
8. Execute
9. Repeat for `scripts/002-seed-mysql-data.sql` (optional)

## Verify Installation

\`\`\`sql
-- Check if database exists
SHOW DATABASES LIKE 'mindflow_db';

-- Select the database
USE mindflow_db;

-- List all tables
SHOW TABLES;

-- Expected output:
-- +------------------------+
-- | Tables_in_mindflow_db  |
-- +------------------------+
-- | users                  |
-- | task_categories        |
-- | tasks                  |
-- | mood_entries           |
-- | journal_entries        |
-- | pomodoro_sessions      |
-- | user_statistics        |
-- +------------------------+

-- Check if demo user exists
SELECT * FROM users;

-- Check sample tasks
SELECT * FROM tasks;
\`\`\`

## Reset Database (if needed)

\`\`\`sql
-- WARNING: This will delete all data!
DROP DATABASE mindflow_db;
CREATE DATABASE mindflow_db;
-- Then run the scripts again
