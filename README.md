
# FastAPI Authentication API (Signup & Signin)

## Objective
Build a backend authentication system using **FastAPI** that supports **user signup and signin** using **JWT-based authentication**.
User details must be securely stored in a **MySQL database**.

---

## Tech Stack
- Backend: FastAPI
- Database: MySQL
- Authentication: JWT (JSON Web Tokens)
- Environment Management: python-dotenv

---

## Functional Requirements

### 1. Signup API

**Endpoint**
POST /api/auth/signup

**Request Body**
{
  "company_name": "string",
  "name": "string",
  "email": "string",
  "address": "string",
  "password": "string"
}

**Rules**
- All fields are mandatory
- Email must be unique
- Password must be hashed before storing
- Store user details in MySQL
- Plain-text passwords must never be stored

**Success Response**
{
  "message": "User registered successfully"
}

---

### 2. Signin API

**Endpoint**
POST /api/auth/signin

**Request Body**
{
  "email": "string",
  "password": "string"
}

**Success Response**
{
  "access_token": "jwt_token_here",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "name": "string",
    "email": "string",
    "company_name": "string"
  }
}

---

## JWT Requirements
- Secret key stored in environment variables
- Token expiration required
- Payload must include user_id and email

---

## Database Schema

users
- id
- company_name
- name
- email (unique)
- address
- password_hash
- created_at

---

## Security Requirements
- Hash passwords
- Never expose passwords
- Use proper HTTP status codes

---

## Deliverables
- GitHub repository
- README.md
- .env.example
