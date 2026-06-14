# PawnShopManagement

> A Laravel 9 admin application for running a pawn shop ("Phú An Khang") — pledge-contract management with item photos, automatic interest and due-date tracking, soft-delete/restore, role-based access, and DataTables-driven CRUD.

![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-9.x-FF2D20?logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Eloquent-4479A1?logo=mysql&logoColor=white)
![Sanctum](https://img.shields.io/badge/Auth-Sanctum-EF4444)
![Vite](https://img.shields.io/badge/Vite-4.x-646CFF?logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/UI-AdminLTE%20%2F%20DataTables-00A65A)

## Overview

PawnShopManagement is the back-office system for a pawn shop. Staff log in to an admin panel and manage **pledge contracts** (`hợp đồng cầm đồ`): each contract records the pawned item and its photo, the customer's name, phone and ID-card number, the pawn date, term, interest rate, principal, accrued interest, and the contract's lifecycle status.

The app is built on Laravel 9 with server-rendered Blade views, Yajra DataTables for AJAX-paginated listings, Sanctum-backed authentication, and an interest/due-date workflow on top of the contract model. A REST API layer (Sanctum tokens) is also exposed under `routes/api.php`.

## Features

- **Pledge-contract management** — create, edit, list and soft-delete pawn contracts via `HopDongCamDoController`, backed by the `hop_dong_cam_dos` table (item name, description, pawner, phone, ID number, pawn/expiry dates, term in days, interest rate, principal `so_tien_cam`, interest `so_tien_lai`, and contract status).
- **Item photo uploads** — each contract can carry an image of the pledged item; uploads are stored under `public/monhang_img/` with the previous file cleaned up on replacement.
- **Input validation** — server-side rules on every contract (Vietnamese phone-number regex, 9/12-digit ID-card regex, required dates and numeric amounts).
- **Soft delete & restore** — records are flagged inactive (`trang_thai = 0`) rather than hard-deleted, with dedicated `getInactiveData` / `restore/{id}` routes to browse and recover archived contracts.
- **AJAX DataTables listings** — index pages fetch JSON through Yajra DataTables with inline edit/delete/restore action buttons.
- **Authentication & password reset** — login, logout and the full forgot-/reset-password email flow handled by `DangNhapController` (routes `password.request`, `password.email`, `password.reset`, `password.update`).
- **Role-based access control** — the custom `CheckChucVu` middleware (`checkchucvu:1|2`) gates routes by a user's `id_chuc_vu`, so administrators and operators see different modules; unauthorized users are redirected to a 403 page.
- **Personal profile** — staff can view and update their own account through `ThongTinCaNhanController`.
- **Activity logging & exports** — Spatie Activitylog and Maatwebsite Excel are wired into the stack for audit trails and spreadsheet export.

> Note: the codebase also carries scaffolding models/controllers from an earlier academic-management template (`GiangVien`, `SinhVien`, `Khoa`, …). The active, production-facing domain is the pawn-contract module described above.

## Tech stack

| Layer | Technology |
|---|---|
| Language | PHP 8.0+ |
| Framework | Laravel 9.19 |
| Auth | Laravel Sanctum 3 |
| ORM / DB | Eloquent over MySQL |
| Data tables | Yajra Laravel DataTables 10 |
| Images | Intervention Image 2 |
| Export | Maatwebsite Excel 3 |
| Audit log | Spatie Laravel Activitylog 4 |
| Frontend build | Vite 4, Axios, Lodash |
| Admin UI | Blade + AdminLTE / DataTables |
| Testing | PHPUnit 9 |

## Getting started

### Prerequisites

- PHP 8.0.2+
- Composer
- Node.js & npm
- MySQL (or another Laravel-supported database)

### Installation

```bash
# 1. Clone
git clone https://github.com/DucMinhNe/PawnShopManagement.git
cd PawnShopManagement

# 2. Install dependencies
composer install
npm install

# 3. Configure environment
cp .env.example .env        # then set DB_* credentials
php artisan key:generate

# 4. Create the schema (and optional sample data)
php artisan migrate
php artisan db:seed

# 5. Run
npm run dev                 # Vite asset server (separate terminal)
php artisan serve
```

The app boots at `http://localhost:8000`. Visit `/admin/dangnhap` to log in; `/` redirects authenticated users to the admin dashboard.

## Project structure

```
.
├── app
│   ├── Http
│   │   ├── Controllers      # HopDongCamDo, DangNhap, ThongTinCaNhan, …
│   │   └── Middleware       # CheckChucVu role gate, auth, …
│   └── Models               # HopDongCamDo, User, …
├── bootstrap
├── config
├── database
│   ├── migrations           # hop_dong_cam_dos schema + leftovers
│   └── seeders              # HopDongCamDoSeeder, …
├── public
│   └── monhang_img          # uploaded item photos
├── resources
│   └── views/admin          # Blade admin panels (hopdongcamdos, …)
├── routes
│   ├── web.php              # admin/auth routes
│   └── api.php              # Sanctum API
├── storage
├── tests
├── artisan
├── composer.json
└── vite.config.js
```

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).
