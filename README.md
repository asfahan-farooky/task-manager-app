# Task Manager App

A Task Manager Full Stack App are build by using the React.js, Node.js, Express.js and MongoDB.

## Features

- You can make the task
- You are view the all task
- You can mark the task as a complete task
- You are delete your task
- We are handele the basic task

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

git clone https://github.com/asfahan-farooky/task-manager-app.git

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
