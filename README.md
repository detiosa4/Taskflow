# TaskFlow - Task Management SaaS

![TaskFlow Banner](https://via.placeholder.com/800x200/3498DB/ffffff?text=TaskFlow+-+Modern+Task+Management)

A modern **full-stack task management application** built with **FastAPI** (Python) and **React + TypeScript**. Designed to showcase clean architecture, JWT authentication, and modern development practices.

## ✨ Features

- ✅ User Registration & Login (JWT Authentication)
- ✅ Create, Read, Update, Delete (CRUD) Tasks
- ✅ Task Status (To Do, In Progress, Done)
- ✅ Priority Levels & Due Dates
- ✅ Responsive & Modern UI with Dark Theme
- ✅ RESTful API with Swagger Documentation
- ✅ Docker & Docker Compose support
- ✅ PostgreSQL Database

## 🛠 Tech Stack

### Backend
- **Python** + **FastAPI**
- **SQLAlchemy** (ORM)
- **PostgreSQL**
- **JWT Authentication**
- **Alembic** (Migrations)

### Frontend
- **React** + **TypeScript**
- **Tailwind CSS**
- **Axios** (API calls)
- **Lucide React** (Icons)

### DevOps
- **Docker** & **Docker Compose**
- **Uvicorn** (ASGI Server)

## 🚀 Quick Start

### Using Docker (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/detiosa4/taskflow.git
cd taskflow

# 2. Start all services
docker-compose up --build
