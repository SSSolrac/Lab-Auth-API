# Lab Authentication API

## Description
An authentication service created with Express.js, MySQL, and JWT. It provides signup, login, logout, and profile endpoints. Security is ensured through bcrypt password hashing and JWT authentication.

## Author
Juan Carlos Gambol

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- Register users with hashed passwords
- Authenticate users and issue JWT
- Logout functionality
- Profile access restricted via token verification

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Set up MySQL database.
3. Configure .env variables (DB, JWT).