# Secure Authentication System

A robust JWT-based authentication system with role-based access control, built with Node.js, Express, and MongoDB.

## Features

- ✅ User registration and login
- ✅ Password encryption with bcrypt (12 salt rounds)
- ✅ JWT token authentication
- ✅ Role-based access control (admin/user)
- ✅ Input validation
- ✅ RESTful API design
- ✅ Environment-based configuration
- ✅ Modular architecture

## Quick Start

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Set up environment variables**
   ```bash
   # Update .env file with your values
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/auth_system
   JWT_SECRET=your_super_secret_jwt_key_here
   JWT_EXPIRE=24h
   BCRYPT_SALT_ROUNDS=12
   ```

3. **Start the server**
   ```bash
   npm run dev  # Development with nodemon
   npm start    # Production
   ```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - User login

### Protected Routes
- `GET /api/user/profile` - Get user profile (requires authentication)
- `GET /api/admin/users` - Get all users (requires admin role)

### Health Check
- `GET /health` - Service health status

## Usage Examples

### Register User
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "role": "user"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

### Access Protected Route
```bash
curl -X GET http://localhost:3000/api/user/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Security Features

- **Password Hashing**: bcrypt with configurable salt rounds
- **JWT Authentication**: Secure token-based authentication
- **Role-based Authorization**: Admin and user role separation
- **Input Validation**: Request validation using express-validator
- **Environment Variables**: Sensitive data protection

## Project Structure

```
authentication/
├── config/
│   └── database.js          # Database connection
├── controllers/
│   └── authController.js    # Authentication logic
├── middleware/
│   ├── auth.js             # JWT & role middleware
│   └── validation.js       # Input validation
├── models/
│   └── User.js             # User data model
├── routes/
│   ├── auth.js             # Auth endpoints
│   ├── user.js             # User endpoints
│   └── admin.js            # Admin endpoints
├── utils/
│   └── jwt.js              # JWT utilities
├── .env                    # Environment variables
├── server.js               # Main application
└── package.json            # Dependencies
```

## Response Format

### Success Response
```json
{
  "message": "Operation successful",
  "token": "jwt_token_here",
  "user": {
    "_id": "user_id",
    "email": "user@example.com",
    "role": "user",
    "createdAt": "2023-01-01T00:00:00.000Z"
  }
}
```

### Error Response
```json
{
  "message": "Error description",
  "errors": [
    {
      "field": "email",
      "message": "Please provide a valid email"
    }
  ]
}
```

## Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (invalid credentials/token)
- `403` - Forbidden (insufficient permissions)
- `409` - Conflict (user already exists)
- `500` - Internal Server Error