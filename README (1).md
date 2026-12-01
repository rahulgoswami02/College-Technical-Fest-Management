# College Technical Fest Management System

A web-based application developed using **PHP and MySQL** to manage college technical festivals. It provides a centralized platform for students to explore events and register, while administrators can manage events, students, and registrations.

## 1. Project Overview

The College Technical Fest Management System reduces manual work involved in organizing college technical festivals. Students can create accounts, view available events, and register online. Administrators can add and update events, manage registrations, and monitor participants.

## 2. Project Objectives

- Provide an online platform for college technical fest management.
- Allow students to register and log in.
- Display event details, dates, venues, and registration fees.
- Enable students to register for events.
- Allow administrators to manage events and registrations.
- Maintain centralized student and participant records.
- Reduce paperwork and manual data entry.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Client-side interactions and validation |
| Bootstrap | Responsive user interface (optional) |
| XAMPP | Local Apache and MySQL server |
| phpMyAdmin | Database administration |
| Visual Studio Code | Code editor |

## 4. Main Modules and Features

### Student Module
1. Student registration
2. Student login and logout
3. View available technical events
4. View event details
5. Register for events
6. View registered events
7. Check registration status
8. Manage student profile

### Admin Module
1. Admin login and logout
2. Admin dashboard
3. Add, edit, and delete events
4. View all events
5. View registered students
6. Manage event registrations
7. Approve or reject registrations
8. View participant counts
9. Generate registration reports

### Event Management Module
1. Create technical events
2. Update event information
3. Set event date and time
4. Add event venue
5. Set maximum participant capacity
6. Set registration fees
7. Open or close event registration

### Registration Module
1. Register students for events
2. Prevent duplicate registrations
3. Store registration details
4. Track registration status
5. Display participant lists

## 5. Project Tasks Explained

| No. | Task | Description |
|---:|---|---|
| 1 | Requirement Analysis | Identify project requirements and user needs. |
| 2 | Database Design | Design MySQL tables and relationships. |
| 3 | UI Design | Create website layouts using HTML and CSS. |
| 4 | Database Connection | Connect PHP application with MySQL. |
| 5 | Student Registration | Develop student account creation. |
| 6 | Student Login | Implement student authentication. |
| 7 | Admin Login | Implement administrator authentication. |
| 8 | Admin Dashboard | Display events, students, and registrations. |
| 9 | Event Management | Add, edit, view, and delete events. |
| 10 | Event Listing | Display available technical events. |
| 11 | Event Registration | Allow students to register for events. |
| 12 | Registration Management | Approve or reject student registrations. |
| 13 | Profile Management | Allow students to view and update profiles. |
| 14 | Validation and Security | Validate input and protect application data. |
| 15 | Testing | Test modules and fix errors. |
| 16 | Deployment | Configure and run the application on a server. |
| 17 | Documentation | Prepare project documentation and README. |

## 6. Project File Structure

```text
College-Technical-Fest-Management/
│
├── admin/
│   ├── dashboard.php
│   ├── login.php
│   ├── logout.php
│   ├── add_event.php
│   ├── edit_event.php
│   ├── delete_event.php
│   ├── manage_events.php
│   ├── manage_students.php
│   ├── manage_registrations.php
│   └── reports.php
│
├── student/
│   ├── dashboard.php
│   ├── register.php
│   ├── login.php
│   ├── logout.php
│   ├── profile.php
│   ├── events.php
│   ├── event_details.php
│   ├── register_event.php
│   └── my_registrations.php
│
├── config/
│   └── database.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navbar.php
│   ├── auth.php
│   └── functions.php
│
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
├── database/
│   └── technical_fest.sql
│
├── index.php
├── about.php
├── contact.php
├── README.md
└── .gitignore
```

> This is a suggested structure. Create each file as you implement the corresponding module.

## 7. Database Design

**Database name:** `technical_fest`

The application uses four main tables:

| Table | Purpose |
|---|---|
| `admins` | Stores administrator accounts. |
| `students` | Stores student details and login credentials. |
| `events` | Stores technical event information. |
| `registrations` | Stores student-to-event registrations. |

### 7.1 Create Database

```sql
CREATE DATABASE technical_fest;
USE technical_fest;
```

### 7.2 Admins Table

```sql
CREATE TABLE admins (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.3 Students Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15),
    college VARCHAR(150),
    course VARCHAR(100),
    roll_number VARCHAR(50),
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.4 Events Table

```sql
CREATE TABLE events (
    id INT AUTO_INCREMENT PRIMARY KEY,
    event_name VARCHAR(150) NOT NULL,
    description TEXT,
    event_date DATE NOT NULL,
    event_time TIME NOT NULL,
    venue VARCHAR(150),
    registration_fee DECIMAL(10,2) DEFAULT 0,
    max_participants INT DEFAULT 100,
    status ENUM('Open', 'Closed', 'Completed') DEFAULT 'Open',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.5 Registrations Table

```sql
CREATE TABLE registrations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('Pending', 'Approved', 'Rejected') DEFAULT 'Pending',

    CONSTRAINT fk_registration_student
        FOREIGN KEY (student_id) REFERENCES students(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_registration_event
        FOREIGN KEY (event_id) REFERENCES events(id)
        ON DELETE CASCADE,

    CONSTRAINT unique_student_event
        UNIQUE (student_id, event_id)
);
```

### 7.6 Database Relationships

- One student can register for many events.
- One event can have many student registrations.
- Each registration belongs to one student and one event.
- Students and events have a many-to-many relationship through the `registrations` table.
- Administrators manage events and registrations.

## 8. PHP Database Connection

Create `config/database.php`:

```php
<?php

$host = "localhost";
$username = "root";
$password = "";
$database = "technical_fest";

$conn = mysqli_connect(
    $host,
    $username,
    $password,
    $database
);

if (!$conn) {
    die("Database connection failed: " . mysqli_connect_error());
}

?>
```

> Update the database credentials according to your local MySQL configuration. Use prepared statements for queries and `password_hash()` / `password_verify()` for passwords.

## 9. Installation and Setup

### Step 1: Install XAMPP

Download and install XAMPP:

https://www.apachefriends.org/

### Step 2: Start Services

Open XAMPP Control Panel and start:
- Apache
- MySQL

### Step 3: Clone the Repository

```bash
git clone https://github.com/your-username/College-Technical-Fest-Management.git
```

Alternatively, download the repository ZIP from GitHub and extract it.

### Step 4: Move the Project Folder

Place the project folder inside:

```text
C:\xampp\htdocs\
```

### Step 5: Create the Database

1. Open `http://localhost/phpmyadmin`.
2. Create a database named `technical_fest`, or run the database SQL script.
3. Execute the SQL statements from this README or import `database/technical_fest.sql`.

### Step 6: Configure Database

Open `config/database.php` and update the host, username, password, and database name if needed.

### Step 7: Run the Project

Open your browser and visit:

```text
http://localhost/College-Technical-Fest-Management/
```

## 10. Security Features

Recommended security measures for implementation:

- Store passwords using PHP `password_hash()`.
- Verify passwords using `password_verify()`.
- Use prepared statements to prevent SQL injection.
- Validate input on the server side.
- Use sessions for authentication.
- Check user roles before opening admin pages.
- Add CSRF tokens to important forms.
- Escape output to reduce cross-site scripting (XSS) risks.
- Regenerate session IDs after login.

## 11. Testing

Test the following functionalities before deployment:

1. Student registration and login.
2. Admin login and logout.
3. Adding, editing, and deleting events.
4. Viewing event details.
5. Registering for an event.
6. Preventing duplicate event registrations.
7. Approving and rejecting registrations.
8. Database connectivity.
9. Form validation.
10. Session handling and access control.

## 12. Future Scope

- Online payment integration
- QR-code-based event entry
- Digital participation certificates
- Email and SMS notifications
- Event feedback and rating system
- Attendance management
- Team-based event registration
- Live event announcements
- Advanced reports and analytics

## 13. Advantages

- Easy event management
- Saves time and reduces paperwork
- Centralized student and event records
- Simple online registration
- Better coordination between students and organizers
- Easier tracking of participants

## 14. Conclusion

The College Technical Fest Management System provides a simple and effective solution for organizing college technical festivals. It helps automate student registration, event management, and participant tracking. PHP handles the application logic, while MySQL stores and manages the system data.

## 15. Project Information

| Detail | Information |
|---|---|
| Project Name | College Technical Fest Management System |
| Backend | PHP |
| Database | MySQL |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap (optional) |
| Local Server | XAMPP |
| Code Editor | Visual Studio Code |

---

**Note:** This README describes the proposed project structure, database schema, and setup process. The listed PHP pages and security features must be implemented in the application; the SQL schema alone does not create a complete working system.

If you find this project useful, consider giving the repository a ⭐ on GitHub.
