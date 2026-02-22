🚀 User Role Management System

A full-stack User Role Management Application built with:

⚛️ React + TypeScript (Frontend)

🟢 Node.js + Express (Backend)

🗄️ MySQL Database

🔐 JWT Authentication

📬 Postman API Collection Included

🗃️ Database Backup Included

📂 Project Structure
user-management-version2/
│
├── backend/                              # Node + Express Backend
├── frontend/                             # React + TypeScript Frontend
├── user_management_db.sql                # MySQL Database Backup
├── User Management API.postman_collection.json
└── README.md
✨ Features

User Registration & Login

JWT Authentication

Role-Based Access (Admin / User)

Protected Routes

Axios Interceptors

MySQL Integration

Secure Password Hashing (bcrypt)

API Testing via Postman

👥 Default Login Credentials
🔐 Admin Access
Email: admin@gmail.com
Password: admin123
👤 User Access
Email: user@gmail.com
Password: user123
🛠️ Installation & Setup Guide
1️⃣ Clone Repository
git clone https://github.com/kekengbam/user-role-app.git
cd user-role-app
2️⃣ Database Setup (MySQL)
Step 1: Create Database
CREATE DATABASE user_management_db;
Step 2: Import Database Backup
mysql -u root -p user_management_db < user_management_db.sql
3️⃣ Backend Setup

Navigate to backend folder:

cd backend

Install dependencies:

npm install

Create .env file inside backend:

PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=user_management_db
JWT_SECRET=your_secret_key

Start backend:

npm start

Backend runs at:

http://localhost:5000
4️⃣ Frontend Setup

Open new terminal:

cd frontend

Install dependencies:

npm install

Start frontend:

npm run dev

or

npm start

Frontend runs at:

http://localhost:3000
🔌 API Base URL

Your frontend is configured to use:

http://localhost:5000/api/v1

Make sure backend is running before logging in.

📬 API Testing

Import the file:

User Management API.postman_collection.json

into Postman to test:

Login

Register

Get Users

Protected Routes

🔐 Role-Based Access
Role	Permissions
Admin	View & Manage Users
User	View Dashboard Only

JWT Token is required for protected routes.

🧠 Authentication Flow

User logs in

Backend generates JWT token

Token stored in localStorage

Axios interceptor attaches token to requests

Backend middleware verifies token

🛡️ Security

Passwords hashed using bcrypt

JWT-based authentication

Protected API routes

Role verification middleware 