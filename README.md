E-commerce Backend Management System (Laravel)

A backend system for an e-commerce application built with Laravel, focusing on RESTful API design, authentication & authorization, user management, and real-time features.

⚠️ Note: This is a team project. This repository is used to clearly present my backend responsibilities and contributions within the team.

👥 Project Type

Team Project – Academic / Learning Purpose

🙋 My Role

Backend Developer

My Responsibilities

Designed and implemented authentication & authorization features (login, logout, update password)

Developed user profile APIs (get/update user information)

Implemented avatar upload and image handling

Built admin authorization middleware and role-based access control (User / Admin)

Developed admin APIs for user management (list users, lock/unlock accounts)

Integrated real-time chat functionality using Pusher

Participated in backend API design and code structure discussion

🚀 Key Backend Features
🔐 Authentication & Authorization

Token-based authentication using Laravel Sanctum

Role-based access control for Admin and User

👤 User Management

User profile management

Password update and avatar upload

👨‍💼 Admin Management

Admin-only APIs for managing user accounts

Middleware-based authorization

💬 Real-time Chat

Real-time messaging using Pusher

Secure event broadcasting for authenticated users

📦 Core Backend

RESTful APIs following MVC architecture

Full CRUD operations

Request validation and centralized error handling

🛠 Tech Stack

Backend Framework: PHP (Laravel)

Database: MySQL

Authentication: Laravel Sanctum

Real-time: Pusher

Tools: Git, GitHub, Postman

📂 Project Structure (Overview)
app/
├── Http/
│ ├── Controllers/
│ ├── Middleware/
│ └── Requests/
├── Models/
└── Services/
⚙️ Setup & Installation

# Clone repository

git clone https://github.com/NguyenVanCong204/ecommerce-backend-laravel.git

# Install dependencies

composer install

# Environment setup

cp .env.example .env
php artisan key:generate

# Database migration

php artisan migrate

# Start server

php artisan serve
📌 Notes for Reviewers

This repository represents my backend contribution in a team-based project

Other parts of the system (frontend / additional features) were handled by other team members

The purpose of this repo is to demonstrate backend skills and understanding, not ownership of the entire system

📄 License

This project is for learning and academic purposes only.
