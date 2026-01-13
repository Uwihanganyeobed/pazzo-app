# AppFlow - Full-Stack Web Application

**AppFlow** is a modern full-stack web application built with React (frontend), Node.js/Express (backend), and MongoDB (database). Features user authentication, role-based access control, and protected routes.

## Project Structure

```
azzo-frontend/
├── frontend/                    # React frontend application
│   ├── public/
│   ├── src/
│   │   ├── components/          # Reusable components
│   │   │   ├── Navigation.jsx   # Navigation bar
│   │   │   └── ProtectedRoute.jsx # Route protection
│   │   ├── context/             # React Context
│   │   │   └── AuthContext.jsx  # Authentication context
│   │   ├── hooks/               # Custom hooks
│   │   │   └── useAuth.jsx      # Auth hook
│   │   ├── pages/               # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Items.jsx
│   │   │   └── Admin.jsx
│   │   └── App.jsx
│   └── package.json
├── backend/                      # Node.js/Express backend server
│   ├── middleware/
│   │   └── auth.js              # Authentication middleware
│   ├── server.js
│   └── package.json
└── README.md
```

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn

## Setup Instructions

### 1. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Configure MongoDB

Make sure MongoDB is running on your system. If using MongoDB Atlas, update the `MONGODB_URI` in `backend/.env`.

### 4. Start the Backend Server

```bash
cd backend
npm start
# or for development with auto-reload:
npm run dev
```

The backend will run on `http://localhost:5000`

### 5. Start the Frontend Development Server

Open a new terminal:

```bash
cd frontend
npm start
```

The frontend will run on `http://localhost:3000`

## Features

### Authentication & Authorization
- ✅ User registration and login with JWT tokens
- ✅ Role-based access control (User & Admin roles)
- ✅ Protected routes with authentication middleware
- ✅ Admin-only routes and features

### Frontend Features
- ✅ Modern React UI with responsive design
- ✅ Navigation bar with user info
- ✅ Login/Register pages
- ✅ Protected routes (requires authentication)
- ✅ Admin dashboard (admin only)
- ✅ Items management with CRUD operations

### Backend Features
- ✅ RESTful API with Express
- ✅ MongoDB database integration
- ✅ JWT authentication
- ✅ Password hashing with bcrypt
- ✅ Route protection middleware
- ✅ Role-based authorization

## API Endpoints

### Authentication Routes (Public)
- `POST /api/auth/register` - Register new user
  - Body: `{ username, email, password }`
- `POST /api/auth/login` - Login user
  - Body: `{ email, password }`
- `GET /api/auth/me` - Get current user info (Protected)

### Item Routes
- `GET /api/items` - Get all items (Public)
- `GET /api/items/:id` - Get single item (Public)
- `POST /api/items` - Create new item (Protected - requires login)
- `PUT /api/items/:id` - Update item (Protected - creator or admin only)
- `DELETE /api/items/:id` - Delete item (Protected - creator or admin only)

### Admin Routes (Admin only)
- `GET /api/users` - Get all users (Admin only)

## Environment Variables

### Backend (.env)
- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string (default: mongodb://localhost:27017/fullstack-app)
- `JWT_SECRET` - Secret key for JWT tokens (default: your-secret-key-change-in-production)

### Frontend
- `REACT_APP_API_URL` - Backend API URL (default: http://localhost:5000/api)

## User Roles

- **User**: Can create, view, update, and delete their own items
- **Admin**: Can do everything a user can do, plus:
  - View all users in the admin dashboard
  - Delete any item (not just their own)

## How Authentication Works

1. **Registration**: User creates account with username, email, and password
   - Password is hashed using bcrypt before saving
   - JWT token is generated and returned
   - Token is stored in localStorage

2. **Login**: User logs in with email and password
   - Password is verified against hashed password
   - JWT token is generated and returned
   - Token is stored in localStorage

3. **Protected Routes**: 
   - Frontend: `ProtectedRoute` component checks if user is authenticated
   - Backend: `authenticate` middleware verifies JWT token
   - Admin routes use `authorize('admin')` middleware

4. **Token Usage**:
   - Token is sent in Authorization header: `Bearer <token>`
   - Token expires after 7 days
   - On logout, token is removed from localStorage

## Technologies Used

- **Frontend**: React, React Router, Axios, CSS3
- **Backend**: Node.js, Express, Mongoose, JWT, bcryptjs
- **Database**: MongoDB

