# VideoBelajar Platform - Database Design

## Overview

VideoBelajar is a web-based video learning platform that provides users access to diverse video-based courses and tutorials. The platform allows users to learn at their own pace and schedule, offering a flexible and convenient way to acquire new skills and knowledge.

VideoBelajar adalah platform pembelajaran video berbasis web yang memberi pengguna akses ke beragam kursus dan tutorial berbasis video. Platform ini memungkinkan pengguna belajar dengan kecepatan dan jadwal mereka sendiri.

## Features

- User registration and authentication
- Tutor management system
- Course categorization and management
- Video-based learning modules
- Progress tracking
- Payment processing
- Course reviews and ratings
- Pre-test assessments

## Database Design

### Entity Relationship Diagram (ERD)

The database consists of 11 main entities with their relationships:

1. **User** - Platform users (students and potential tutors)
2. **Tutor** - Instructors who create courses
3. **Kategori_Kelas** - Course categories
4. **Produk_Kelas** - Main course/product entity
5. **Modul_Kelas** - Course modules
6. **Material** - Learning materials (videos, summaries, quizzes)
7. **Kelas_Saya** - User course enrollments
8. **Order** - Purchase orders
9. **Pembayaran** - Payment transactions
10. **Pretest** - Course prerequisite tests
11. **Review** - Course reviews and ratings

### Key Relationships

- Users can become tutors (1:1)
- Tutors create multiple courses (1:N)
- Courses contain multiple modules with materials (1:N:N)
- Users enroll in courses through orders and payments
- Users can review courses they've taken

## Files Structure

```
├── README.md
├── VideoBelajar_ERD_Analysis.md      # Detailed entity analysis
├── VideoBelajar_ERD_Diagram.drawio   # Visual ERD diagram
├── videobelajar_database.sql         # Database schema
└── images/
    └── videobelajar_erd.png          # ERD screenshot
```

## Database Setup

### Option 1: Online Database (OneCompiler)

For quick testing and demonstration without local installation:

1. **Visit OneCompiler MySQL:**

   - Go to [https://onecompiler.com/mysql](https://onecompiler.com/mysql)
   - No installation required - runs directly in your browser

2. **Import Database Schema:**
   - Copy the contents of `videobelajar_database.sql`
   - Paste into the OneCompiler editor
   - Click "Run" to execute the schema

### Option 2: Local MySQL Installation

#### Prerequisites

1. **Install MySQL (if not installed):**

   ```bash
   # Using Homebrew (macOS)
   brew install mysql

   # Or download from https://dev.mysql.com/downloads/mysql/
   ```

2. **Start MySQL Server:**

   ```bash
   # Using Homebrew
   brew services start mysql

   # Or using MySQL directly
   sudo /usr/local/mysql/support-files/mysql.server start

   # Check if MySQL is running
   brew services list | grep mysql
   ```

3. **Verify MySQL is running:**

   ```bash
   # Check MySQL process
   ps aux | grep mysql

   # Check port 3306
   lsof -i :3306
   ```

### Troubleshooting Connection Issues

If you get "Can't connect to MySQL server" error:

1. **Check MySQL status:**

   ```bash
   brew services list | grep mysql
   ```

2. **Force restart MySQL:**

   ```bash
   brew services stop mysql
   brew services start mysql
   ```

3. **Try connecting via command line first:**

   ```bash
   mysql -u root -p
   ```

4. **If MySQL won't start, try:**

   ```bash
   sudo mysql.server start
   # Or
   sudo launchctl load -w /Library/LaunchDaemons/com.oracle.oss.mysql.mysqld.plist
   ```

5. **Create database manually:**
   ```sql
   mysql -u root -p
   CREATE DATABASE videobelajar;
   exit
   ```

#### Method 1: Command Line

1. Import the SQL schema:
   ```sql
   mysql -u username -p < videobelajar_database.sql
   ```

#### Method 2: GUI Tools (TablePlus / Sequel Ace)

**Note:** First connect without specifying a database, then create/select the database.

#### TablePlus

1. **Connection URL:**
   ```
   mysql://root:@127.0.0.1:3306
   ```
2. **Manual Connection:**

   - Host: `127.0.0.1`
   - Port: `3306`
   - User: `root` (or your MySQL username)
   - Password: (leave empty if no password set)
   - Database: (leave empty initially)

3. **Import SQL File:**
   - Open TablePlus and connect to your MySQL server
   - Right-click on connection → "Import" → "From SQL Dump"
   - Select `videobelajar_database.sql` file
   - Click "Import"

#### Sequel Ace

1. **Connection Settings:**

   - Name: `VideoBelajar`
   - Host: `127.0.0.1`
   - Username: `your_username`
   - Password: `your_password`
   - Database: `videobelajar`
   - Port: `3306`

2. **Import SQL File:**
   - Connect to your MySQL server
   - Go to "File" → "Import"
   - Select `videobelajar_database.sql` file
   - Click "Import"

#### Database Features

The database includes:

- All table structures with proper constraints
- Foreign key relationships
- Indexes for performance optimization
- Data validation rules

## ERD Visualization

Open `VideoBelajar_ERD_Diagram.drawio` in [draw.io](https://app.diagrams.net) to view the complete entity relationship diagram with:

- Color-coded entities
- Relationship labels and cardinalities
- Professional styling with shadows and rounded corners

## Technical Specifications

- **Database**: MySQL
- **Tables**: 11 entities
- **Relationships**: 13 defined relationships
- **Constraints**: Primary keys, foreign keys, unique constraints
- **Indexes**: Performance-optimized queries

## Usage

This database design supports a complete video learning platform with user management, content delivery, payment processing, and progress tracking capabilities.
