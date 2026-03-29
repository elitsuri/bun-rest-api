# Bun REST API

> High-performance REST API built with Bun, Elysia, and PostgreSQL

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
TypeScript, Deno, Oak, PostgreSQL

## 🏗️ Architecture
Backend service with TypeScript, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/bun-rest-api
cd bun-rest-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
