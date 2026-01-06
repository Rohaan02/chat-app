# 💬 Two-User Chat Application

A simple real-time text-based chat application built with **React + Vite** on the frontend and **AdonisJS v6** on the backend, using **Supabase (PostgreSQL)** as the database.

---

## 🧱 Tech Stack

### Frontend

- React
- Vite
- Node.js 22

### Backend

- AdonisJS v6
- Lucid ORM
- VineJS Validators
- Node.js 22

### Database

- Supabase (PostgreSQL)

### Infrastructure

- Docker & Docker Compose
- Centralized Environment Configuration

---

## ✨ Features

- User Registration (Name, Email, Password)
- Secure Password Hashing
- User Login
- One-to-One Text Messaging
- Chat History Between Two Users
- PostgreSQL Database via Supabase
- RESTful API Architecture

---

## 📁 Project Structure

```bash
root/
│
├── chat-app-backend/          # AdonisJS v6 backend
│ ├── app/
│ │ ├── controllers/
│ │ ├── models/
│ │ ├── services/
│ │ └── validators/
│ ├── config/
│ ├── database/
│ │ └── migrations/
│ ├── start/
│ │ └── routes.ts
│ ├── .env
│ └── Dockerfile
│
├── chat-app-frontend/         # React + Vite frontend
│ ├── src/
│ ├── .env
│ └── Dockerfile
│
├── docker-compose.yml
└── README.md
```

---

## 🔐 Authentication Flow

1. User registers with name, email, password
2. Password is hashed using Adonis Hash
3. Login verifies hashed password
4. Authenticated users can send messages

---

## 💬 Chat Flow

- User A sends a message to User B
- Messages are stored in Supabase (Postgres)
- Chat history is fetched using sender & receiver IDs

---

## ⚙️ Environment Setup

### Requirements

- Node.js v22
- Docker Desktop
- Supabase Account

---

## 🐳 Docker Usage

```bash
docker-compose up --build
```

---

## 🗄 Supabase Notes

- Supabase is used only as a PostgreSQL database
- No need for MySQL Workbench
- Use Supabase Dashboard or pgAdmin/TablePlus if needed

---

## 🚀 Future Enhancements

- JWT Authentication
- WebSocket / Realtime Chat
- Message Read Status
- Typing Indicators
- User Online Status

---

## 👨‍💻 Author

**Rohaan Nadeem**: [rohaannadeem2@gmail.com](mailto:rohaannadeem2@gmail.com)

Full Stack Developer

AWS | MERN | AdonisJS
