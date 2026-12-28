🌐 **Language:**

English | [Bahasa Indonesia](README-ID.md)

# WiraKampus — Campus Entrepreneurship & Marketplace Web App

**WiraKampus is a native PHP and MySQL web application styled with Bootstrap 5 and custom CSS that serves as a campus entrepreneurship marketplace, enabling students and campus sellers to showcase products and services across categories (Food, Jasa/Services, Preloved, Styling), manage seller storefronts, bookmark items, and administer users and listings.**

---

## Table of Contents

- [Overview & Key Features](#overview--key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started (Local)](#getting-started-local)
- [Database Setup & Configuration](#database-setup--configuration)
- [Security & Production Notes](#security--production-notes)

---

## Overview & Key Features

- **Authentication & Session Protection:** Includes user registration (`register.php`), login (`login.php`), logout (`logout.php`), and centralized authentication middleware (`helper/auth.php`).
- **Public Landing Page & Product Catalog:** Features a homepage (`index.php`), browsable catalog (`catalog/index.php`), and individual product detail pages (`catalog/detail.php`) showcasing campus categories such as **Food**, **Jasa (Services)**, **Preloved**, and **Styling**.
- **Product Management (CRUD):** Full create, read, update, and delete workflow for product listings (`products/dashboard.php`, `create.php`, `store.php`, `edit.php`, `update.php`, `delete.php`) with local image uploads stored in `uploads/products/`.
- **Seller Dashboard & Storefront Management:** Dedicated seller portal (`seller-dashboard/index.php`, `edit.php`, `update-store.php`) for managing store details and listings.
- **User Profiles (Private & Public):** Personal profile management (`profile/index.php`) with profile picture uploads (`uploads/profiles/`) and public seller/user profile pages (`profile/public.php`).
- **Bookmarks:** Users can view and manage their saved/bookmarked products (`bookmarks/index.php`, `bookmarks/dashboard.php`, `bookmarks/delete.php`).
- **Admin Dashboard & User Management:** Role-specific administrative interface (`admin-dashboard/index.php`, `components/sidebar-admin.php`) with full CRUD user management (`users/dashboard.php`, `create.php`, `store.php`, `edit.php`, `update.php`, `delete.php`).
- **Modular UI Components:** Reusable navigation and sidebar partials (`components/navbar.php`, `components/sidebar.php`, `components/sidebar-admin.php`) paired with page-specific stylesheets.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Native PHP (procedural/modular PHP scripts) |
| Database | MySQL / MariaDB (`db/db-wirakampus.sql`) |
| Frontend Framework | Bootstrap 5 (bundled CSS & JS in `css/` and `js/`) |
| Custom Styling | Modular CSS (`css/globals.css`, `css/style.css`, and page-specific `style_*.css` files) |
| Media Storage | Local filesystem uploads (`uploads/products/`, `uploads/profiles/`) |
| Local Server | Apache / PHP stack (e.g., XAMPP, Laragon, MAMP, or PHP built-in server) |

---

## Project Structure

```text
wirakampus-website-main/
├── index.php                     # Public landing page
├── login.php                     # User login page
├── register.php                  # User registration page
├── logout.php                    # Session termination handler
├── admin-dashboard/
│   └── index.php                 # Admin overview dashboard
├── bookmarks/
│   ├── index.php                 # Public/user bookmarks view
│   ├── dashboard.php             # Dashboard bookmarks view
│   └── delete.php                # Remove bookmark handler
├── catalog/
│   ├── index.php                 # Product catalog listing
│   └── detail.php                # Product detail view
├── components/
│   ├── navbar.php                # Reusable top navigation bar
│   ├── sidebar.php               # Seller/user dashboard sidebar
│   └── sidebar-admin.php         # Admin dashboard sidebar
├── css/
│   ├── bootstrap*.css            # Bundled Bootstrap 5 stylesheets
│   ├── globals.css               # Global styles & design tokens
│   ├── style.css                 # Base shared styles
│   └── style_*.css               # Page-specific styles (index, login, register, catalog, detail, bookmark, dashboard, dashboard-admin, profile, public)
├── db/
│   └── db-wirakampus.sql         # MySQL database schema & seed dump
├── helper/
│   ├── auth.php                  # Authentication & session guard helper
│   └── connection.php            # Database connection configuration
├── img/                          # Static UI assets (logo_WK.png, category banners, backgrounds)
├── js/                           # Bundled Bootstrap 5 JavaScript files
├── products/
│   ├── dashboard.php             # Product listing table
│   ├── create.php                # Add product form
│   ├── store.php                 # Create product handler
│   ├── edit.php                  # Edit product form
│   ├── update.php                # Update product handler
│   └── delete.php                # Delete product handler
├── profile/
│   ├── index.php                 # User profile & edit page
│   └── public.php                # Public user/seller profile view
├── seller-dashboard/
│   ├── index.php                 # Seller overview dashboard
│   ├── edit.php                  # Edit store profile form
│   └── update-store.php          # Update store handler
├── uploads/
│   ├── products/                 # Uploaded product images
│   └── profiles/                 # Uploaded user profile avatars
└── users/
    ├── dashboard.php             # Admin user management table
    ├── create.php                # Add user form
    ├── store.php                 # Create user handler
    ├── edit.php                  # Edit user form
    ├── update.php                # Update user handler
    └── delete.php                # Delete user handler
```

---

## Prerequisites

- **PHP 7.4 or higher** (with `mysqli` or `pdo_mysql` extension enabled)
- **MySQL 5.7+ / 8.0+ or MariaDB 10.4+**
- **Local Web Server** such as **XAMPP**, **Laragon**, **WAMP**, or **MAMP**
- **phpMyAdmin** or the `mysql` CLI for importing `db/db-wirakampus.sql`

---

## Getting Started (Local)

1. **Extract or clone the repository** into your web server's document root (e.g., `htdocs/wirakampus-website-main` in XAMPP or `www/wirakampus-website-main` in Laragon).
2. **Start Apache and MySQL** from your local server control panel.
3. **Import the database** using `db/db-wirakampus.sql` (see [Database Setup & Configuration](#database-setup--configuration)).
4. **Verify database credentials** in `helper/connection.php` so they match your local MySQL host, username, password, and database name.
5. **Ensure upload directories are writable** (`uploads/products/` and `uploads/profiles/`) so new product and profile images can be saved.
6. **Open the application in your browser:**

   ```text
   http://localhost/wirakampus-website-main/
   ```

   *(Alternatively, run PHP's built-in development server from the project root:)*

   ```bash
   php -S localhost:8000
   ```

   Then visit `http://localhost:8000/`.

---

## Database Setup & Configuration

1. Open **phpMyAdmin** (or your MySQL CLI) and create a new database matching the database name configured in `helper/connection.php` (for example, `db-wirakampus` or `wirakampus`—check `helper/connection.php` and `db/db-wirakampus.sql` to confirm the exact name).
2. Import `db/db-wirakampus.sql` into the newly created database:

   ```bash
   # Example via MySQL CLI
   mysql -u root -p <your_database_name> < db/db-wirakampus.sql
   ```

3. Open `helper/connection.php` and update the connection parameters (host, username, password, and database name) if your local environment uses custom credentials.

---

## Security & Production Notes

- **Database Credentials:** Keep production credentials out of version control and restrict database user privileges before deploying to a live server.
- **Upload Security:** Ensure `uploads/products/` and `uploads/profiles/` reject script execution (e.g., via `.htaccess` rules) and validate uploaded file types and sizes on the server side.
- **Sample Uploads:** The `uploads/` directory in this archive contains sample `.png` product and profile images; clean up unused test files before production deployment.