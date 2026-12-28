# Car Rental System (PHP & MySQL)

A web-based car rental management system built with **PHP** and **MySQL** for browsing vehicles, booking cars, handling payments, and managing rentals from an admin panel.

## Features

- **Customer Side**: Sign up, log in, browse cars, submit bookings, make payments, check booking status, and message the admin.
- **Admin Panel** (`/admin`): Add or delete vehicles, view client requests, approve bookings, and manage customer messages.
- **Database Tables**: `admin`, `cars`, `client`, `hire`, `message` (schema & sample data in `db/cars.sql`).

## Tech Stack

- **Backend**: PHP (`mysqli`)
- **Database**: MySQL
- **Frontend**: HTML, CSS, JavaScript (jQuery)

## Quick Start (XAMPP / WAMP)

1. Copy this folder into your local server directory (e.g., `htdocs/car-rental`).
2. Start **Apache** and **MySQL** in XAMPP/WAMP.
3. Open **phpMyAdmin**, create a database named `cars`, and import `db/cars.sql`.
4. Check DB settings in `includes/config.php` (defaults: host `localhost`, user `root`, empty password, db `cars`).
5. Open `http://localhost/car-rental/` in your browser.
6. Admin panel: `http://localhost/car-rental/admin/` (default seed credentials in `db/cars.sql`: `admin` / `admin` — change before deploying).
