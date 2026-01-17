# Workout Buddy

A full-stack MERN (MongoDB, Express, React, Node.js) application designed to help users track their daily workouts. This project demonstrates a complete authentication flow, protected API routes, and global state management using React Context.

## 🚀 Features

* **User Authentication:** Secure Signup and Login functionality using **JSON Web Tokens (JWT)** and **bcrypt** for password hashing.
* **Workout Management:** Users can view, add, and delete workout entries (Title, Load, Reps).
* **Protected Routes:** Backend middleware ensures that only authenticated users can access or modify their own data.
* **Global State Management:** Utilizes **React Context API** (`AuthContext` & `WorkoutContext`) to manage user session and workout data across the application.
* **Custom Hooks:** Implemented custom hooks (`useLogin`, `useSignup`, `useLogout`) to abstract authentication logic.
* **Responsive Design:** specific styles for a clean user interface.

## 🛠️ Tech Stack

**Frontend:**
* React.js (v18)
* React Router DOM
* React Context API
* Date-fns (for timestamp formatting)

**Backend:**
* Node.js
* Express.js
* MongoDB & Mongoose
* JWT (Authentication) & Bcrypt (Security)

## 📂 Project Structure

```bash
├── backend
│   ├── controllers/      # Logic for User and Workout routes
│   ├── middleware/       # requireAuth middleware for protecting routes
│   ├── models/           # Mongoose schemas (User, Workout)
│   ├── routes/           # API endpoints
│   └── server.js         # Entry point and DB connection
└── frontend
    ├── src
    │   ├── context/      # Auth and Workout state contexts
    │   ├── hooks/        # Custom hooks for auth and data
    │   ├── pages/        # Login, Signup, and Home pages
    │   └── components/   # UI components (Forms, Details)

    
