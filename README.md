# Online Tourism Management System (PHP + Cloudflare D1 + Docker)

A full-stack Online Tourism Management System built with PHP 8.2, AdminLTE / Bootstrap, and **Cloudflare D1 (SQLite)** over the Cloudflare D1 REST API, ready for containerized deployment on **Render (Docker)**.

## Features

### Public Portal
- **Tour Package Showcase & Search**: Browse active tour packages with cover images, star ratings, pricing, and keyword search (`?page=packages&q=...`).
- **Package Details & Reviews**: Multi-image carousel, full itinerary/description, average star ratings, and verified traveler feedback (`?page=view_package&id=...`).
- **Customer Authentication**: Registration and login using `password_hash()` (bcrypt) and `password_verify()`.
- **Tour Booking & Management**: Book tours with preferred travel dates, edit pending booking schedules, cancel bookings, submit ratings/reviews on completed tours, and update profile credentials (`?page=my_account`, `?page=edit_account`).
- **Contact & Inquiries**: Submit inquiries saved directly to Cloudflare D1.

### Admin Dashboard (`/admin/`)
- **Overview Metrics**: Live counts for packages, bookings (including pending), unread inquiries, and reviews.
- **Package Management**: Create, update, upload/remove images, toggle status, and delete tour packages.
- **Booking Management**: View customer booking details and update statuses (`Pending`, `Confirmed`, `Cancelled`, `Done`).
- **Inquiries & Reviews**: Read/delete customer inquiries and moderate feedback.
- **System Info & Admin Profile**: Update site name, short name, logo, cover banner, About Us, Privacy Policy, and admin account credentials.

## Security & Architecture
- **Cloudflare D1 REST Client** (`includes/D1Client.php`): Parameterized `?` bindings, atomic `batch()` execution, `curl` with TLS stream fallback, and `ping()` health check.
- **Environment Loader** (`includes/env.php`): Loads local `.env` without overwriting container environment variables; supports both `CF_*` and `CLOUDFLARE_*` variable names.
- **Security Controls** (`includes/security.php`):
  - Proxy-aware `HttpOnly`, `SameSite=Lax`, and HTTPS `Secure` session cookies.
  - Strict allowlist routing on `?page=` (prevents LFI).
  - Server-side role authorization on all admin pages and AJAX endpoints (`type = 1`).
  - Output escaping (`htmlspecialchars`) and Summernote rich-HTML sanitization.
  - MIME-sniffed image upload validation and path-traversal protection.
  - `.htaccess` blocking direct HTTP access to `.env`, `schema.sql`, and `includes/`.

## Project Structure
```text
├── admin/                  # Admin dashboard & management views
├── assets/                 # Public theme CSS, JS, and images
├── classes/                # DBConnection, Login, Master, SystemSettings, Users
├── dist/                   # AdminLTE CSS, JS, and placeholder assets
├── includes/               # env.php, D1Client.php, security.php
├── plugins/                # Frontend vendor libraries (jQuery, Bootstrap, DataTables, etc.)
├── uploads/                # Package & branding images
├── health.php              # JSON health endpoint for Render (/health.php)
├── schema.sql              # Cloudflare D1 SQLite schema & seed data
├── Dockerfile              # php:8.2-apache container configuration
├── render.yaml             # Render Docker blueprint
└── .env.example            # Environment variable template
```

## Local Setup

1. Copy `.env.example` to `.env` and fill in your Cloudflare D1 credentials:
   ```env
   CF_ACCOUNT_ID=your_cloudflare_account_id
   CF_API_TOKEN=your_cloudflare_api_token
   CF_D1_DATABASE_ID=your_cloudflare_d1_database_id
   APP_ENV=local
   APP_TIMEZONE=Asia/Manila
   ```
2. Import `schema.sql` into your Cloudflare D1 database.
3. Start the PHP development server:
   ```bash
   php -S 127.0.0.1:8000
   ```
4. Verify health at `http://127.0.0.1:8000/health.php`.

## Default Seed Accounts

| Role     | Username | Password   | Login URL        |
|----------|----------|------------|------------------|
| Admin    | `admin`  | `admin123` | `/admin/`        |
| Customer | `jsmith` | `user123`  | `/` (Login modal)|
| Customer | `cblake` | `user123`  | `/` (Login modal)|

> Change default passwords immediately after deploying to production.

## Render (Docker) Deployment

1. Push this repository to GitHub (`main` branch).
2. In Render, create a new **Web Service** (or Blueprint from `render.yaml`) connected to your repository with **Docker** runtime and Health Check Path `/health.php`.
3. Add `CF_ACCOUNT_ID`, `CF_API_TOKEN`, and `CF_D1_DATABASE_ID` in **Environment -> Add from .env**.
4. Deploy and verify `/health.php` returns `{"status":"ok","database":"connected"}`.
