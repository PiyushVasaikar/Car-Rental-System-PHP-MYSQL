# Car Rental System (PHP & MySQL)

A web-based car rental management system for browsing vehicles, booking cars, handling payments, and managing rentals from an admin panel.

## Screenshot

![Car Rental Home Page](screenshots/home.png)

## Features

- **Customer Side**: Sign up, log in, browse cars, submit bookings, make payments, check booking status, and message the admin.
- **Admin Panel** (`/admin`): Add or delete vehicles, view client requests, approve bookings, and manage customer messages.
- **Database Tables**: `admin`, `cars`, `client`, `hire`, `message` (schema & sample data in `db/cars.sql`).

## Languages Used

- PHP
- SQL
- HTML
- CSS
- JavaScript

## Quick Start (XAMPP / WAMP)

1. Copy this folder into your local server directory (e.g., `htdocs/car-rental`).
2. Start **Apache** and **MySQL** in XAMPP/WAMP.
3. Open **phpMyAdmin**, create a database named `cars`, and import `db/cars.sql`.
4. Check DB settings in `includes/config.php` (defaults: host `localhost`, user `root`, empty password, db `cars`).
5. Open `http://localhost/car-rental/` in your browser.
6. Admin panel: `http://localhost/car-rental/admin/` (default seed credentials in `db/cars.sql`: `admin` / `admin` — change before deploying).
