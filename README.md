# fastapi-users-api

# User Management API

Simple REST API for managing users with basic CRUD operations.

## Features

- Create users with name, age, and email
- Get all users
- Get specific user by ID
- Automatic data validation with Pydantic

## Setup
```bash
uvicorn main:app --reload
```

## API Endpoints

### Create User
**POST** `/users`
```json
{
  "name": "John Doe",
  "age": 25,
  "email": "john@example.com"
}
```

### Get All Users
**GET** `/users`

### Get User by ID
**GET** `/users/{id}`

## Interactive Docs
Visit `http://localhost:8000/docs`

## Tech Stack
- FastAPI
- Pydantic
- Python 3.9+

## What I Learned
- FastAPI basics
- Pydantic models for data validation
- REST API design
- Path and query parameters

---

