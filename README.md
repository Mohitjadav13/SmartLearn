# SmartLearn - Learning Management System

A comprehensive, full-stack learning management system (LMS) that empowers educators to create structured courses and enables students to learn interactively with real-time progress tracking. Built with modern technologies (Laravel, React, MySQL), SmartLearn provides a scalable platform for online education with role-based access control, secure authentication, and an intuitive user interface.

### What is SmartLearn?
SmartLearn is designed to bridge the gap between teachers and students in the digital learning space. Teachers can organize their curriculum into courses, chapters, and lessons, while students can enroll, track their learning progress, and complete lessons at their own pace. The platform features secure authentication, responsive design for all devices, and a clean API for integration with other tools.

### Key Highlights
- **For Teachers**: Create and manage courses, organize content into chapters and lessons, publish courses, track student enrollment and progress
- **For Students**: Browse and enroll in courses, access learning materials, track progress, mark lessons as complete
- **Security**: JWT token-based authentication with Laravel Sanctum, secure password hashing
- **Modern Stack**: Full-stack approach with RESTful API, responsive React frontend, and scalable Laravel backend
- **Real-time**: Instant enrollment status, live progress updates, immediate lesson completion tracking

## Tech Stack

- **Backend**: Laravel 12, PHP 8.2+, MySQL 5.7+
- **Frontend**: React 19, Tailwind CSS, Vite
- **Authentication**: Laravel Sanctum

## Features

- User registration and login with roles (Student/Teacher)
- Role-based dashboards
- Course management (Teachers)
- Student enrollment
- Progress tracking
- Responsive design

## Installation

### Prerequisites
- PHP 8.2+
- Node.js 14+
- MySQL 5.7+
- Composer
- Git

### Setup

1. Clone the repository
```bash
git clone <repository-url>
cd smartlearn1
```

2. Backend setup
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

3. Frontend setup
```bash
cd ../frontend
npm install
```

## Running the Project

**Terminal 1 - Backend:**
```bash
cd backend
php artisan serve
# Runs on http://localhost:8000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
# Runs on http://localhost:5173
```

Open http://localhost:5173 in your browser.

## Database

Create a MySQL database named `smartlearn` before running migrations.

## API Endpoints

### Public Routes
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Protected Routes (Requires token)
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - Logout
- `GET /api/courses` - List courses
- `POST /api/courses` - Create course (Teacher)
- `GET /api/courses/{id}` - Course details
- `POST /api/courses/{id}/enroll` - Enroll in course (Student)

## Project Structure

```
smartlearn1/
├── backend/          # Laravel API
│   ├── app/
│   ├── routes/
│   ├── database/
│   └── config/
├── frontend/         # React app
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── context/
│   └── package.json
└── README.md
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Port 8000 in use | `php artisan serve --port=8001` |
| Port 5173 in use | `npm run dev -- --port 3000` |
| Database error | Check MySQL is running, verify `.env` |
| CORS error | Check `config/cors.php` |

## Development

### Backend Commands
```bash
cd backend

# Serve app
php artisan serve

# Run migrations
php artisan migrate

# Create controller
php artisan make:controller ControllerName
```

### Frontend Commands
```bash
cd frontend

# Development
npm run dev

# Build
npm run build

# Lint
npm run lint
```

## Default Credentials

For testing:
- Email: `student@smartlearn.com` / Password: `password123` (Student)
- Email: `teacher@smartlearn.com` / Password: `password123` (Teacher)

## Resources

- [Laravel Docs](https://laravel.com/docs)
- [React Docs](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)


