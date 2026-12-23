<div align="center">

# BNSP Programmer Exam Training

### Employee Payroll & Loan Management System

**Sistem Penggajian dan Pinjaman Karyawan**

A Laravel-based web application developed as a practical training project for programmer competency assessment preparation.

[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)

[Overview](#overview) · [Features](#features) · [Technology](#tech-stack) · [Database](#database-design) · [Installation](#getting-started) · [Developer](#developer)

</div>

<!-- Optional: add a project screenshot to docs/dashboard.png, then uncomment:
<p align="center">
  <img src="docs/dashboard.png" alt="Employee payroll and loan management dashboard" width="850" />
</p>
-->

---

## Overview

**BNSP Programmer Exam Training** is a web-based employee payroll and loan management application created for hands-on programming practice in preparation for a BNSP/LSP competency assessment.

The application simulates a company's internal administrative processes, from managing employee records and job positions to recording employee loans, calculating monthly salaries, and generating printable payroll reports.

The project demonstrates the implementation of programming fundamentals in a practical business scenario using Laravel's Model–View–Controller (MVC) architecture.

> This is an independent educational and portfolio project, not an official BNSP examination platform or a production-ready payroll system.

## Features

| Module | Description |
| --- | --- |
| **Authentication** | User registration, login, logout, and password-reset routes through Laravel Breeze authentication scaffolding. |
| **Dashboard** | Displays the number of employees, job positions, and active employee loans. |
| **Job Position Management** (Jabatan) | Create, view, update, and delete job positions, including basic salary and meal allowance. |
| **Employee Management** (Karyawan) | Maintain employee records, unique employee identification numbers, assigned job positions, and employment dates. |
| **Employee Loan Management** (Pinjaman) | Loan records, installment calculation, repayment tenor, and active/settled status. Create/update currently require a schema correction described below. |
| **Payroll Processing** (Penggajian) | Process employee salaries by month and year, calculate loan deductions and net salary, list or delete salary records, and check for duplicate payroll entries. |
| **Payroll Reports** (Laporan Gaji) | Filter salary records by period and view total deductions and net salaries. |
| **Salary Slips & Recaps** | Open individual salary slips and payroll recaps in print-ready browser views. |

### Payroll Calculation

The current application calculates monthly net salary using:

```text
Net Salary = Basic Salary + Meal Allowance - Loan Deduction
```

The monthly loan installment is calculated as the loan amount divided by the repayment tenor, rounded up to the nearest whole currency unit.

### Application Workflow

```mermaid
flowchart TD
    A[Register or log in] --> B[Dashboard]
    B --> C[Manage job positions]
    C --> D[Manage employees]
    D --> E[Manage employee loan records]
    D --> F[Select employee and payroll period]
    E --> F
    F --> G[Calculate salary and applicable deduction]
    G --> H[Save payroll record]
    H --> I[View and filter payroll reports]
    I --> J[Print salary slip or payroll recap]
```

## Programming Competencies

This project provides practical experience with:

- Object-oriented programming using PHP.
- MVC architecture and Laravel routing.
- CRUD operations and server-side request validation.
- Relational database design, migrations, and foreign keys.
- Eloquent ORM relationships and database queries.
- Authentication and session-based access to application routes.
- Business logic and numerical calculations.
- Report generation and printable HTML views.
- Dependency management and basic automated testing.

## Tech Stack

| Technology | Role |
| --- | --- |
| **PHP 8.3+** | Server-side programming language |
| **Laravel 13** | Application framework and MVC architecture |
| **Laravel Blade** | Server-rendered templates |
| **Laravel Breeze** | Authentication scaffolding |
| **Bootstrap 5.3 / SB Admin** | Main application dashboard and administrative interface |
| **Tailwind CSS 3 / Alpine.js** | Authentication layouts and frontend components |
| **Vite 8** | Frontend asset bundling |
| **SQLite** | Default local database in the environment template |
| **Eloquent ORM** | Data access and relational models |
| **PHPUnit** | Feature and unit testing framework |

The repository also contains Dompdf and Laravel Excel dependencies, as well as an Excel export class. Direct PDF/Excel download endpoints are not currently exposed by the application routes.

## Database Design

The system uses four primary business tables and Laravel's authentication tables.

```mermaid
erDiagram
    JABATAN ||--o{ KARYAWAN : assigned_to
    KARYAWAN ||--o{ PINJAMAN : has
    KARYAWAN ||--o{ PENGGAJIAN : receives

    JABATAN {
        int id_jabatan PK
        string nama_jabatan
        int gapok
        int tunjangan_makan
    }

    KARYAWAN {
        int id_karyawan PK
        string nik UK
        string nama_karyawan
        int id_jabatan FK
        date tgl_masuk
    }

    PINJAMAN {
        int id_pinjaman PK
        int id_karyawan FK
        int jumlah_pinjaman
        int tenor
        int cicilan_per_bulan
        string status
    }

    PENGGAJIAN {
        int id_penggajian PK
        int id_karyawan FK
        string bulan_tahun
        int potongan_pinjaman
        int gaji_bersih
    }
```

The `users` table manages application accounts separately from employee master data.

## Project Structure

```text
BNSP-Programmer-Exam-Training/
├── app/
│   ├── Exports/                # Payroll Excel export class
│   ├── Http/
│   │   ├── Controllers/        # Modules and authentication logic
│   │   └── Requests/           # Request validation classes
│   └── Models/                 # Eloquent business models
├── database/
│   ├── migrations/            # Database schema
│   ├── factories/             # User factory
│   └── seeders/               # Sample training data
├── resources/
│   ├── css/                   # Frontend styles
│   ├── js/                    # Frontend scripts
│   └── views/                 # Blade pages and components
├── routes/
│   ├── web.php                 # Application routes
│   └── auth.php                # Authentication routes
├── tests/                     # Feature and unit tests
├── .env.example               # Environment configuration template
├── composer.json              # PHP dependencies and scripts
├── package.json               # Frontend dependencies and scripts
└── README.md
```

## Getting Started

### Prerequisites

- PHP 8.3 or 8.4 (compatible with the supplied dependency lockfile).
- Composer.
- Node.js 20.19+ within the 20.x series, or Node.js 22.12+.
- npm.
- SQLite with the PDO SQLite PHP extension enabled.
- PHP extensions required by Composer, including mbstring, DOM/XML, GD and ZIP.

### 1. Clone the repository

```bash
git clone https://github.com/dmstrio/BNSP-Programmer-Exam-Training.git
cd BNSP-Programmer-Exam-Training
```

### 2. Install dependencies

```bash
composer install
npm ci
```

### 3. Set up the environment

macOS / Linux (or Git Bash):

```bash
cp .env.example .env
touch database/database.sqlite
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
New-Item -ItemType File -Path database/database.sqlite
```

The included environment template is configured for SQLite by default. On a fresh local setup, keep the following setting in your `.env` file:

```dotenv
DB_CONNECTION=sqlite
```

If you need to specify the SQLite database file explicitly, use an absolute path in `DB_DATABASE`.

Generate the application key:

```bash
php artisan key:generate
```

### 4. Run database migrations

```bash
php artisan migrate
```

Optional: populate a **new, empty training database** with demonstration records.

```bash
php artisan db:seed
```

> **Important:** The current dummy-data seeder deletes existing records from the four business tables before inserting sample data and relies on predictable IDs. Only run it on a freshly migrated, disposable training database. It does not create a login account.

### 5. Build assets and start the application

```bash
npm run build
php artisan serve
```

Open **[http://127.0.0.1:8000](http://127.0.0.1:8000)** and use the registration page to create your local account. After logging in, you can access the dashboard.

For development with live frontend rebuilding, run the following after setup:

```bash
composer run dev
```

This starts the server, queue listener, log monitor, and Vite development server through the script defined in `composer.json`.

## Main Application Routes

| URL | Purpose |
| --- | --- |
| `/login` | User login |
| `/register` | Create an account |
| `/dashboard` | Dashboard overview |
| `/jabatan` | Job position management |
| `/karyawan` | Employee management |
| `/pinjaman` | Loan records |
| `/penggajian` | Payroll records |
| `/laporan-gaji` | Payroll reports |
| `/slip-gaji/{id}` | Printable individual salary slip |
| `/laporan-gaji/cetak-rekap` | Printable payroll recap |

The business routes are protected by Laravel's authentication middleware.

## Tests

The repository includes PHPUnit tests and Laravel Breeze authentication-related feature tests. To run the existing test suite:

```bash
php artisan test
```

Or use the Composer script:

```bash
composer run test
```

Test results should be reviewed against the current application routes; a passing test suite is not verified for this snapshot.

## Development Notes

Some parts of the project remain intentionally suitable for training and further improvement:

- **Loan date schema:** `PinjamanController` and the loan forms require `tanggal_pengajuan`, but the included loan migration does not define that column. Add a compatible migration before using the loan create/update workflow with a fresh database.
- **Loan deduction logic:** The payroll controller uses the first active loan and counts prior payroll records containing deductions. Per-loan repayment history and multiple simultaneous loans would require more precise tracking.
- **Reporting:** Salary slips and recaps use browser printing; PDF/Excel download routes could be integrated in a future iteration.
- **Production readiness:** The application currently uses basic authentication rather than granular role-based authorization. Protect employee data, add stronger authorization and payroll validation, and use non-demo data only in appropriately secured environments.
- **Tests:** The default example test expects HTTP 200 on the root route, while the application currently redirects that route to login. Update the test to match the intended behavior.

Keep `.env` and database credentials private.

## Developer

**@dmstrio**

Programmer training project · 2026

[GitHub Profile](https://github.com/dmstrio) · [Source Repository](https://github.com/dmstrio/BNSP-Programmer-Exam-Training)

---

<div align="center">

**Learn. Build. Improve.**

Built as a practical software development portfolio project.

</div>
