# Backend Authentication API

## Overview
This project is a backend authentication system developed using Node.js, Express.js, MongoDB, JWT, and Express Validator. It provides user registration, login, input validation, and a JWT-protected profile API. All APIs are tested using Postman.

---

## Tech Stack
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT Authentication
- Express Validator
- Postman

---

## Project Structure
controllers/
models/
routes/
middleware/
validators/
config/
postman-tests/
server.js


---

## Environment Variables
Create a `.env` file in the root directory:


> Note: The `.env` file is excluded from the repository.

---

## API Endpoints
- **POST** `/api/auth/register` – Register a new user
- **POST** `/api/auth/login` – Login user and generate JWT
- **GET** `/api/user/profile` – Protected route (JWT required)

---

## Validation Rules
- Name is required
- Email must be in valid format
- Password must be at least 8 characters
- Custom error messages using Express Validator
- Structured JSON error responses

---

## API Testing
All APIs were tested using Postman. Screenshots are available in the `postman-tests` folder:
- Postman Collection
- Failed Validation Response
- Successful Registration
- Successful Login
- JWT Protected API Access

---


---

## Submission Details
- Public GitHub repository
- Postman screenshots included
- `.env` file not committed


## Postman Test Screenshots
<img width="1328" height="715" alt="register-success png" src="https://github.com/user-attachments/assets/77487a3c-a728-400e-bf52-598431892a20" />
<img width="1319" height="671" alt="validation-error png" src="https://github.com/user-attachments/assets/729e9f60-fd95-47a8-be37-3094abcbb667" />
<img width="1344" height="663" alt="login-success png" src="https://github.com/user-attachments/assets/d35119ce-bb2b-4522-847e-b0998d501aad" />
<img width="1344" height="655" alt="jwt-protected-api png" src="https://github.com/user-attachments/assets/a4e7ab80-281c-42ac-a71c-38f868addc71" />
