# Authentication System Architecture

## Overview
Secure JWT-based authentication system with role-based access control, built with Node.js, Express, and MongoDB.

## Data Models

### User Model
```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  password: String (bcrypt hashed),
  role: String (enum: ['user', 'admin'], default: 'user'),
  createdAt: Date,
  updatedAt: Date
}
```

## API Endpoints

### Authentication Routes
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login

### Protected Routes
- `GET /api/user/profile` - Get user profile (authenticated)
- `GET /api/admin/users` - Get all users (admin only)

## JWT Token Flow

1. **Registration/Login**: User provides credentials
2. **Token Generation**: Server creates JWT with user ID and role
3. **Token Storage**: Client stores token (localStorage/cookies)
4. **Request Authentication**: Client sends token in Authorization header
5. **Token Verification**: Middleware validates token and extracts user data
6. **Role Authorization**: Additional middleware checks user role for protected routes

## Security Features

- **Password Hashing**: bcrypt with 12 salt rounds
- **JWT Tokens**: Signed with secret, 24h expiration
- **Input Validation**: express-validator for request validation
- **Role-based Access**: Middleware for admin/user permissions
- **Environment Variables**: Sensitive data in .env file

## Middleware Stack

1. **CORS**: Cross-origin resource sharing
2. **JSON Parser**: Express built-in JSON middleware
3. **Validation**: Input validation middleware
4. **Authentication**: JWT token verification
5. **Authorization**: Role-based access control

## Error Handling

- **400**: Bad Request (validation errors)
- **401**: Unauthorized (invalid credentials/token)
- **403**: Forbidden (insufficient permissions)
- **409**: Conflict (user already exists)
- **500**: Internal Server Error