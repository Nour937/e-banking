# 💳 E-Banking Platform

> Secure web banking application built with Spring Boot & Angular.

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-blue?style=flat-square)

---

## 📋 Overview

A full-stack secure banking web application with a Spring Boot REST backend and Angular SPA frontend. Supports account management, transfers, transaction history, and a role-based admin interface.

---

## ✨ Features

### 👤 Customer Portal
- Secure login with JWT + refresh tokens
- Dashboard: account balance, recent transactions
- Internal transfers between accounts
- External transfer with IBAN validation
- Downloadable transaction history (PDF)
- Profile and security settings

### 🔧 Admin Panel
- User & account management
- Transaction monitoring and audit logs
- Block / activate accounts
- System reports and statistics

### 🔐 Security
- JWT authentication with refresh token rotation
- BCrypt password hashing
- HTTPS enforcement
- CORS configuration
- Input validation on all endpoints
- Role-based access: ADMIN / CUSTOMER

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot 3, Spring Security |
| Frontend | Angular 17, TypeScript, Angular Material |
| Database | MySQL |
| Auth | JWT (JJWT library) |
| API | REST (Spring MVC) |
| Tools | Maven, Git, Postman, Docker |

---

## 🗂️ Project Structure

```
e-banking/
├── backend/                        # Spring Boot API
│   └── src/main/java/
│       ├── controllers/            # REST controllers
│       ├── services/               # Business logic
│       ├── repositories/           # JPA repositories
│       ├── models/                 # JPA entities
│       ├── security/               # JWT + Spring Security
│       └── dto/                    # Data Transfer Objects
├── frontend/                       # Angular app
│   └── src/app/
│       ├── auth/                   # Login, guards
│       ├── dashboard/              # Main dashboard
│       ├── transfers/              # Transfer flow
│       ├── admin/                  # Admin module
│       └── shared/                 # Components, services
└── docker-compose.yml
```

---

## 🚀 Local Installation

### Backend (Spring Boot)

```bash
cd backend

# Configure application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/ebanking
# spring.datasource.username=root
# spring.datasource.password=

# Build and run
mvn clean install
mvn spring-boot:run
# API runs on http://localhost:8080
```

### Frontend (Angular)

```bash
cd frontend
npm install
ng serve
# App runs on http://localhost:4200
```

### With Docker

```bash
docker-compose up --build
```

---

## 📡 Key API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | User authentication |
| POST | `/api/auth/refresh` | Refresh JWT token |
| GET | `/api/accounts/{id}` | Get account info |
| GET | `/api/transactions` | Get transaction history |
| POST | `/api/transfers` | Create a transfer |
| GET | `/api/admin/users` | List all users (Admin) |

---

## 👨‍💻 Developer

**Nour Mtir** — Full Stack Developer  
📧 nourmtir36@gmail.com · [GitHub](https://github.com/Nour937) · [LinkedIn](https://linkedin.com/in/nour-mtir)
