# Hotel Booking System

A Laravel 11-based Hotel Booking & Reservation system. Users can create, view, edit, and delete hotel bookings, filter available hotels by date, and manage their profile — all with role-based authentication and a responsive Tailwind CSS UI.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB3?style=flat-square&logo=php)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=flat-square&logo=laravel)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

---

## 📸 Features

- **User Authentication** — Register, login, logout, password reset, email verification, and profile management (Laravel Breeze).
- **Create Booking** — Add a new hotel booking with date, hotel name, event name, and description.
- **Booking List** — View all bookings in a table with Edit and Delete actions.
- **Edit & Update** — Modify existing booking details.
- **Delete Booking** — Remove bookings you no longer need.
- **Date Filter** — Filter available hotels by booking date via AJAX (returns JSON results).
- **Public Welcome Page** — Browse all bookings as hotel cards with a "Book Now" action and SweetAlert2 confirmation.
- **Responsive UI** — Built with Tailwind CSS, Vite, and Alpine.js; dark mode support.
- **Database** — MySQL/MariaDB with migrations and an included SQL dump (`sql/booking-system.sql`).

---

## 🛠 Requirements

| Requirement | Version |
|-------------|---------|
| PHP | ^8.2 |
| Composer | Latest |
| Laravel Framework | ^11.31 |
| Node.js & npm | Latest (for frontend assets) |
| Database | MySQL / MariaDB |
| Extensions | `bcmath`, `ctype`, `fileinfo`, `json`, `mbstring`, `openssl`, `pdo`, `tokenizer`, `xml` |

---

## 📦 Installation

```bash
# 1. Clone the repository
git clone https://github.com/hasanuzzamanpriyam/Hotel-Booking.git
cd Hotel-Booking/Booking-system

# 2. Install PHP dependencies
composer install

# 3. Install JavaScript dependencies
npm install

# 4. Set up environment file
cp .env.example .env
php artisan key:generate

# 5. Configure your database in .env
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=booking-system
# DB_USERNAME=root
# DB_PASSWORD=

# 6. Run migrations
php artisan migrate

# 7. (Optional) Seed the database
php artisan db:seed

# 8. Compile frontend assets
npm run dev     # for development
# or
npm run build   # for production

# 9. Start the application
php artisan serve
```

Visit `http://localhost:8000` in your browser.

---

## 🗺 Main Routes

| Method | Route | Name | Description | Auth |
|--------|-------|------|-------------|------|
| `GET` | `/` | `/` | Welcome page — browse all bookings | No |
| `GET` | `/filterByDate` | `filterByDate` | AJAX filter bookings by date (JSON) | No |
| `GET` | `/dashboard` | `dashboard` | Create a new booking | Yes |
| `POST` | `booking` | `booking.store` | Store a new booking | Yes |
| `GET` | `booking_list` | `booking.list` | List all bookings | Yes |
| `GET` | `booking_edit/{id}` | `booking.edit` | Edit a booking form | Yes |
| `POST` | `booking_update/{id}` | `booking.update` | Update a booking | Yes |
| `GET` | `booking_delete/{id}` | `booking.delete` | Delete a booking | Yes |

Authentication routes (register, login, password reset, email verification, profile) are provided by Laravel Breeze.

---

## 🗄 Database Schema

### `bookings` table

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| `id` | bigint unsigned | No | Primary key |
| `booking_date` | date | No | Date of the booking |
| `hotel_name` | varchar(255) | No | Name of the hotel |
| `user_id` | bigint unsigned | No | Foreign key to `users` |
| `event_name` | varchar(255) | Yes | Name of the event |
| `description` | text | Yes | Booking description |
| `created_at` / `updated_at` | timestamp | Yes | Timestamps |

Relationships:
- `User` hasMany `Booking`
- `Booking` belongsTo `User`

An offline SQL dump is provided at `sql/booking-system.sql` (phpMyAdmin export) for quick database setup.

---

## 🧰 Tech Stack

- **Backend:** Laravel 11, PHP 8.2
- **Frontend:** Tailwind CSS, Vite, Alpine.js
- **Authentication:** Laravel Breeze
- **Notifications:** SweetAlert2
- **Database:** MySQL / MariaDB
- **HTTP Client:** Axios

---

## 🔐 Default Credentials

From the included SQL dump (`sql/booking-system.sql`):

| Field | Value |
|-------|-------|
| Name | Priyam |
| Email | `admin@gmail.com` |
| Password | (set via the SQL dump hash) |

You can also register your own account at `/register`.

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

---

## 👤 Author

**Hasanuzzaman Priyam**  
[https://github.com/hasanuzzamanpriyam](https://github.com/hasanuzzamanpriyam)
