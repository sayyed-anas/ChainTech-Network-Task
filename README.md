# Task Management REST API (Backend)

A simple and clean **Task Management (To-Do List) REST API** built using **Node.js, Express.js, and MongoDB**.
This API allows users to create, view, update, delete, and mark tasks as completed with proper validation and error handling.

---

# Features

- Create Task
- Get All Tasks
- Get Single Task
- Update Task
- Delete Task
- Mark Task as Completed
- Prevent duplicate completion
- MongoDB Data Persistence
- Validation (Title required)
- Error Handling Middleware
- Clean MVC Structure

---

# Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- dotenv

---

# Project Structure

```
backend/
│
├── config/
│   └── db.js
│
├── models/
│   └── Task.js
│
├── controllers/
│   └── taskController.js
│
├── routes/
│   └── taskRoutes.js
│
├── middleware/
│   └── errorMiddleware.js
│
├── .env
├── server.js
└── package.json
```

---

# Installation & Setup

### 1️. Clone Repository

```
git clone https://github.com/sayyed-anas/ChainTech-Network-Task.git
```

### 2️. Install Dependencies

```
npm install
```

### 3️. Create `.env` File

Create `.env` in root folder:

```
PORT=5000
```

---

# Run the Server

Development mode:

```
npm run dev
```

Production mode:

```
npm start
```

Server will start at:

```
http://localhost:5000
```

---

# API Endpoints

### Create Task

```
POST /api/tasks
```

Body:

```
{
  "title": "Learn Node",
  "description": "Practice REST API"
}
```

---

### Get All Tasks

```
GET /api/tasks
```

---

### Get Single Task

```
GET /api/tasks/:id
```

Example:

```
GET /api/tasks/67e4c2f0d4b8a9a1a7b12345
```

---

### Update Task

```
PUT /api/tasks/:id
```

Body:

```
{
  "title": "Updated Task",
  "description": "Updated description"
}
```

---

### Mark Task Complete

```
PATCH /api/tasks/:id/complete
```

---

### Delete Task

```
DELETE /api/tasks/:id
```

---

# Testing with Postman

1. Open Postman
2. Use base URL:

```
http://localhost:5000/api/tasks
```

3. Test all endpoints listed above

---

# Validation Rules

- Task title is required
- Cannot mark already completed task
- Invalid ID returns error
- Proper status codes used

---

# Dependencies

```
express
mongoose
dotenv
nodemon (dev)
```

---

# Status Codes

- 200 → Success
- 201 → Created
- 400 → Bad Request
- 404 → Not Found
- 500 → Server Error

---

# Author

Syed Anas
