# Task Manager App

A simple full stack Task Manager application built using React, Node.js, Express, and MongoDB.

## Features

- Create tasks
- View all tasks
- Mark tasks as completed
- Delete tasks
- Basic error handling and loading states

## Tech Stack

Frontend:
- React
- Axios

Backend:
- Node.js
- Express

Database:
- MongoDB (MongoDB Compass)

## Project Structure

task-manager-app/
│
├── backend/
├── frontend/

## Setup Instructions

### 1. Clone the repository

git clone <your-repo-link>

### 2. Backend Setup

cd backend  
npm install  

Create a `.env` file and add:

PORT=5000  
MONGO_URI=mongodb://127.0.0.1:27017/taskmanager  

Run backend:

npm run dev  

---

### 3. Frontend Setup

cd frontend  
npm install  

Run frontend:

npm start  

---

## API Endpoints

- GET /tasks
- POST /tasks
- PATCH /tasks/:id
- DELETE /tasks/:id

---

## Assumptions / Trade-offs

- Used MongoDB instead of in-memory storage for persistence
- Kept UI simple and focused on functionality
- No authentication included as it was not required
- Minimal styling used to keep focus on core functionality

---

## Author

Md Asfahan
