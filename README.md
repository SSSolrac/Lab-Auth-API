# Lab Authentication API

## Description
A hands-on authentication API using Express.js, MySQL, and JWT. It features signup, login, logout, and a token-protected profile route. Postman was used to test all endpoints.

## Author
Karl Siquian

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- Secure user signup with bcrypt
- Login & JWT token generation
- Logout functionality
- Profile access behind JWT middleware

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Set up MySQL database.
3. Configure .env variables (DB, JWT).