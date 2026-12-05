# Tolerra API

Backend API for the Tolerra application, built with Laravel 12, Laravel Sanctum, PostgreSQL, and Cloudinary.

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)

## Features

- Authentication and registration for users and instructors
- Course, category, chapter, and course-detail management
- Course enrollment and learning progress tracking
- Course ratings and top reviews
- Community threads and comments
- User profiles and notifications
- Disability verification workflows for administrators
- Instructor course management
- Cloudinary integration for media storage

## Technology Stack

| Area | Technology |
|---|---|
| Language | PHP 8.2+ |
| Framework | Laravel 12 |
| Authentication | Laravel Sanctum |
| Database | PostgreSQL |
| File/media storage | Cloudinary |
| Testing | Pest PHP, PHPUnit |
| Frontend tooling | Vite 5, Laravel Vite Plugin |
| Code style | Laravel Pint |

## Repository Structure

```text
app/
├── Http/
│   └── Controllers/       # API request handlers
├── Models/                # Eloquent models
└── Providers/             # Laravel service providers
database/
├── factories/             # Model factories
├── migrations/            # Database schema migrations
└── seeders/               # Database seed data
routes/
├── api.php                # REST API route definitions
└── web.php                # Web routes
tests/
├── Feature/               # HTTP and integration tests
└── Unit/                  # Unit tests
config/                    # Laravel configuration
resources/                 # Views and frontend assets
public/                    # Public web root
```

## Main Domain Models

The application is organized around the following Eloquent models:

- `User` — application users and instructors
- `Course` — learning courses
- `Category` — course categories
- `Chapter` — course sections or lessons
- `Enrollment` — student-course enrollments
- `Progress` — learning progress for chapters and courses
- `Rating` — course reviews and ratings
- `Thread` and `Comment` — community discussions
- `Notification` — user notifications
- `Badge` — user achievements
- `DisabilityVerification` — administrator disability verification records

## Prerequisites

- PHP 8.2 or newer
- Composer
- Node.js and npm
- PostgreSQL
- A Cloudinary account (for media uploads)

## Local Installation

1. Clone the repository:

```bash
git clone https://github.com/tolerra/tolerra-api.git
cd tolerra-api
```

2. Install PHP dependencies:

```bash
composer install
```

3. Install frontend dependencies:

```bash
npm install
```

4. Create your local environment file:

```bash
cp .env.example .env
```

5. Generate the application key:

```bash
php artisan key:generate
```

6. Configure PostgreSQL in `.env`:

```dotenv
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=tolerra_api
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

Create the database before running migrations:

```sql
CREATE DATABASE tolerra_api;
```

7. Configure Cloudinary if media uploads are used:

```dotenv
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

8. Run database migrations:

```bash
php artisan migrate
```

Optionally seed the database:

```bash
php artisan db:seed
```

## Running the Application

Start the Laravel development server:

```bash
php artisan serve
```

The API is typically available at:

```text
http://127.0.0.1:8000
```

For frontend assets, run Vite in development mode:

```bash
npm run dev
```

Build production assets:

```bash
npm run build
```

## API Base URL

All routes in `routes/api.php` are exposed beneath the `/api` prefix:

```text
http://127.0.0.1:8000/api
```

### Connectivity Test

```http
GET /api/test
```

Example response:

```json
{
  "message": "Hello World!"
}
```

### Public Routes

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/courses` | List courses |
| `GET` | `/api/courses/recommendation` | List top-rated recommended courses |
| `GET` | `/api/courses/{course_id}` | Get course details |
| `GET` | `/api/categories` | List categories |
| `GET` | `/api/courses/ratings/top-reviews` | List top course reviews |
| `GET` | `/api/courses/{course_id}/ratings` | List ratings for a course |
| `POST` | `/api/register/{role}` | Register a user or instructor |
| `POST` | `/api/login` | Log in a user |
| `GET` | `/api/threads` | List threads |
| `GET` | `/api/threads/{thread_id}` | Get thread details |

### Protected Routes

The following routes require a Laravel Sanctum bearer token:

```http
Authorization: Bearer <token>
```

| Area | Method | Endpoint | Description |
|---|---|---|---|
| Profile | `GET` | `/api/user/{user_id}/profile` | Get a user profile |
| Profile | `PUT` | `/api/user/{user_id}/profile` | Update a user profile |
| Courses | `POST` | `/api/instructor/courses` | Add a course |
| Courses | `GET` | `/api/courses/enrolled/{course_id}` | Get enrolled course details |
| Courses | `GET` | `/api/courses/instructor/{instructor_id}` | List instructor courses |
| Courses | `PUT` | `/api/courses/{course_id}` | Update a course |
| Courses | `DELETE` | `/api/courses/{course_id}` | Delete a course |
| Chapters | `POST` | `/api/instructor/courses/{course_id}/chapter` | Add a chapter |
| Chapters | `GET` | `/api/courses/{course_id}/chapter/{chapter_id}` | Get chapter details |
| Chapters | `PUT` | `/api/instructor/courses/{course_id}/chapter/{chapter_id}` | Update a chapter |
| Chapters | `DELETE` | `/api/instructor/courses/{course_id}/chapter/{chapter_id}` | Delete a chapter |
| Threads | `POST` | `/api/threads` | Create a thread |
| Threads | `POST` | `/api/threads/{thread_id}/comment` | Comment on a thread |
| Enrollment | `POST` | `/api/student/courses/{course_id}/enroll` | Enroll in a course |
| Enrollment | `GET` | `/api/student/enrolled-course` | List enrolled courses |
| Notifications | `GET` | `/api/notifications/{user_id}` | List notifications |
| Notifications | `PUT` | `/api/notifications/{user_id}/{notification_id}` | Update a notification |
| Ratings | `POST` | `/api/courses/{course_id}/rate` | Submit a course rating |
| Progress | `POST` | `/api/{enrollment_id}/chapters/{chapter_id}/progress` | Create chapter progress |
| Progress | `GET` | `/api/{enrollment_id}/chapters/{chapter_id}/progress` | Check chapter progress |
| Progress | `GET` | `/api/{enrollment_id}/progress` | Check course progress |
| Admin | `GET` | `/api/admin/disability-verifications` | List disability verifications |
| Admin | `GET` | `/api/admin/disability-verifications/{id}` | Get a verification |
| Admin | `PUT` | `/api/admin/disability-verifications/{id}` | Update a verification |

## Testing

Run the complete Pest/PHPUnit test suite:

```bash
php artisan test
```

Run a specific test file:

```bash
php artisan test tests/Feature/ExampleTest.php
```

The test environment configuration is defined in `phpunit.xml`.

## Code Quality

Format PHP code with Laravel Pint:

```bash
./vendor/bin/pint
```

Commit messages use Conventional Commits conventions, configured through Commitlint and Husky.

## Deployment

The repository includes a `Procfile`, suitable for platforms that use process declarations:

```text
web: vendor/bin/heroku-php-apache2 public/
```

A production deployment should:

1. Set `APP_ENV=production` and `APP_DEBUG=false`.
2. Generate a unique `APP_KEY`.
3. Configure PostgreSQL and Cloudinary credentials as environment variables.
4. Run `composer install --optimize-autoloader --no-dev`.
5. Run `php artisan migrate --force`.
6. Run `php artisan config:cache`, `route:cache`, and `view:cache`.
7. Build frontend assets with `npm ci && npm run build`.

## Contributing

1. Create a feature branch from `main`.
2. Make your changes and add tests.
3. Run the test suite and Laravel Pint.
4. Create a pull request with a clear description of the change.

## License

This project is based on the Laravel application skeleton and is licensed under the MIT License. No Tolerra-specific license file is currently present in the repository.
