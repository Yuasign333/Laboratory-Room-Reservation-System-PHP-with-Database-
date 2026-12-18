# Laboratory-Room-Reservation-System-PHP-with-Database-

# Classroom and Laboratory Room Reservation System

A web-based classroom and laboratory room reservation system built with **PHP** and a **relational database (MySQL)**. It lets students and faculty check real-time room schedules, request lab bookings, and manage room allocations.

## Features

- Check real-time classroom and laboratory schedules
- Request room and lab bookings
- Manage room allocations
- Separate access for students and faculty

## Tech Stack

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Local server:** XAMPP (Apache + MySQL)

## Getting Started

### Requirements

- PHP 8.0 or newer
- MySQL / MariaDB
- Apache (XAMPP recommended)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Move the project folder into your server directory (for XAMPP: `htdocs/`).
3. Start **Apache** and **MySQL** in the XAMPP Control Panel.
4. Create a database (for example `room_reservation`) in phpMyAdmin.
5. Import the SQL file:
   ```
   database/<your-file>.sql
   ```
6. Update the database settings in `<config-file>.php`:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "";
   $db   = "room_reservation";
   ```
7. Open `http://localhost/<project-folder>/` in your browser.

## Project Structure

```
<project-folder>/
├── database/      SQL schema and sample data
├── includes/      Database connection and shared files
├── assets/        CSS, JavaScript, images
└── index.php      Entry point
```

## Usage

1. Log in as a student or faculty member.
2. Browse the schedule of a classroom or laboratory.
3. Submit a booking request for an available time slot.
4. Faculty or administrators review and manage room allocations.

## Author

**Yuan Miguel V. Mendoza**
BSIT (AI/ML), Southville International School and Colleges

## License

This project was made for academic purposes.
