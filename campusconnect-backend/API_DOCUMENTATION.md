# API Documentation

Complete API reference for CampusConnect Lite Backend.

## Base URL

- **Development:** `http://localhost:5000`
- **Production:** `https://your-app.onrender.com`

## Authentication

Most endpoints require a JWT token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

Token expires after 24 hours.

---

## 📌 Authentication Endpoints

### Register User

**POST** `/api/auth/register`

Register a new user account.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "student"  // Optional: "student" or "admin", defaults to "student"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "65a1b2c3d4e5f6a7b8c9d0e1",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "student"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Responses:**
- `400` - Missing required fields or user already exists
- `500` - Server error

---

### Login

**POST** `/api/auth/login`

Authenticate and receive JWT token.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": "65a1b2c3d4e5f6a7b8c9d0e1",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "student"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Responses:**
- `400` - Missing email or password
- `401` - Invalid credentials
- `500` - Server error

---

### Get Current User

**GET** `/api/auth/me`

Get currently authenticated user's information.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "65a1b2c3d4e5f6a7b8c9d0e1",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "student"
    }
  }
}
```

**Error Responses:**
- `401` - Not authenticated or invalid token
- `500` - Server error

---

## 📅 Event Endpoints

### Get All Events

**GET** `/api/events`

Retrieve all events (accessible to all authenticated users).

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
      "title": "Tech Symposium 2024",
      "description": "Annual technology symposium",
      "date": "2024-03-15T09:00:00.000Z",
      "createdBy": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
        "name": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2024-01-10T10:00:00.000Z",
      "updatedAt": "2024-01-10T10:00:00.000Z"
    }
  ]
}
```

---

### Get Single Event

**GET** `/api/events/:id`

Get details of a specific event.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
    "title": "Tech Symposium 2024",
    "description": "Annual technology symposium",
    "date": "2024-03-15T09:00:00.000Z",
    "createdBy": {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
      "name": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2024-01-10T10:00:00.000Z",
    "updatedAt": "2024-01-10T10:00:00.000Z"
  }
}
```

**Error Responses:**
- `404` - Event not found
- `500` - Server error

---

### Create Event

**POST** `/api/events`

Create a new event (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Request Body:**
```json
{
  "title": "Tech Symposium 2024",
  "description": "Annual technology symposium",
  "date": "2024-03-15T09:00:00.000Z"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Event created successfully",
  "data": {
    "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
    "title": "Tech Symposium 2024",
    "description": "Annual technology symposium",
    "date": "2024-03-15T09:00:00.000Z",
    "createdBy": {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
      "name": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2024-01-10T10:00:00.000Z",
    "updatedAt": "2024-01-10T10:00:00.000Z"
  }
}
```

**Error Responses:**
- `400` - Missing required fields
- `403` - Access denied (not admin)
- `500` - Server error

---

### Update Event

**PUT** `/api/events/:id`

Update an existing event (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Request Body:**
```json
{
  "title": "Updated Event Title",
  "description": "Updated description",
  "date": "2024-03-20T09:00:00.000Z"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Event updated successfully",
  "data": {
    "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
    "title": "Updated Event Title",
    "description": "Updated description",
    "date": "2024-03-20T09:00:00.000Z",
    "createdBy": {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
      "name": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2024-01-10T10:00:00.000Z",
    "updatedAt": "2024-01-15T10:00:00.000Z"
  }
}
```

**Error Responses:**
- `404` - Event not found
- `403` - Access denied (not admin)
- `500` - Server error

---

### Delete Event

**DELETE** `/api/events/:id`

Delete an event and all associated registrations (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Event and associated registrations deleted successfully"
}
```

**Error Responses:**
- `404` - Event not found
- `403` - Access denied (not admin)
- `500` - Server error

---

## 📝 Registration Endpoints

### Register for Event

**POST** `/api/register/:eventId`

Register the authenticated student for an event (Student only).

**Headers:**
```
Authorization: Bearer <student_token>
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Successfully registered for the event",
  "data": {
    "_id": "65a1b2c3d4e5f6a7b8c9d0e3",
    "user": {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
      "name": "John Doe",
      "email": "john@example.com"
    },
    "event": {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
      "title": "Tech Symposium 2024",
      "description": "Annual technology symposium",
      "date": "2024-03-15T09:00:00.000Z"
    },
    "createdAt": "2024-01-10T10:00:00.000Z",
    "updatedAt": "2024-01-10T10:00:00.000Z"
  }
}
```

**Error Responses:**
- `400` - Already registered for this event
- `403` - Access denied (not student)
- `404` - Event not found
- `500` - Server error

---

### Get My Registrations

**GET** `/api/register/my-registrations`

Get all events the authenticated student is registered for.

**Headers:**
```
Authorization: Bearer <student_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e3",
      "event": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
        "title": "Tech Symposium 2024",
        "description": "Annual technology symposium",
        "date": "2024-03-15T09:00:00.000Z"
      },
      "createdAt": "2024-01-10T10:00:00.000Z"
    }
  ]
}
```

**Error Responses:**
- `403` - Access denied (not student)
- `500` - Server error

---

### Cancel Registration

**DELETE** `/api/register/:eventId`

Cancel registration for an event (Student only).

**Headers:**
```
Authorization: Bearer <student_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Registration cancelled successfully"
}
```

**Error Responses:**
- `404` - Registration not found
- `403` - Access denied (not student)
- `500` - Server error

---

## 👨‍💼 Admin Endpoints

### Get Admin Statistics

**GET** `/api/admin/stats`

Get comprehensive dashboard statistics (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalUsers": 150,
      "totalEvents": 25,
      "totalRegistrations": 320
    },
    "users": {
      "total": 150,
      "students": 145,
      "admins": 5
    },
    "events": {
      "total": 25,
      "upcoming": 10,
      "past": 15
    },
    "registrations": {
      "total": 320,
      "lastSevenDays": 45
    },
    "popularEvents": [
      {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
        "registrationCount": 50,
        "title": "Tech Symposium 2024",
        "date": "2024-03-15T09:00:00.000Z"
      }
    ]
  }
}
```

**Error Responses:**
- `403` - Access denied (not admin)
- `500` - Server error

---

### Get All Registrations

**GET** `/api/admin/registrations`

Get all event registrations across the system (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "count": 320,
  "data": [
    {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e3",
      "user": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
        "name": "John Doe",
        "email": "john@example.com",
        "role": "student"
      },
      "event": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
        "title": "Tech Symposium 2024",
        "description": "Annual technology symposium",
        "date": "2024-03-15T09:00:00.000Z"
      },
      "createdAt": "2024-01-10T10:00:00.000Z"
    }
  ]
}
```

**Error Responses:**
- `403` - Access denied (not admin)
- `500` - Server error

---

### Get Event Registrations

**GET** `/api/admin/registrations/:eventId`

Get all registrations for a specific event (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "count": 50,
  "event": "Tech Symposium 2024",
  "data": [
    {
      "_id": "65a1b2c3d4e5f6a7b8c9d0e3",
      "user": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e1",
        "name": "John Doe",
        "email": "john@example.com",
        "role": "student"
      },
      "event": {
        "_id": "65a1b2c3d4e5f6a7b8c9d0e2",
        "title": "Tech Symposium 2024",
        "description": "Annual technology symposium",
        "date": "2024-03-15T09:00:00.000Z"
      },
      "createdAt": "2024-01-10T10:00:00.000Z"
    }
  ]
}
```

**Error Responses:**
- `404` - Event not found
- `403` - Access denied (not admin)
- `500` - Server error

---

## 🔒 Error Response Format

All errors follow this format:

```json
{
  "success": false,
  "message": "Error description",
  "errors": []  // Optional: array of validation errors
}
```

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors, missing fields)
- `401` - Unauthorized (invalid or missing token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error

---

## 📌 Testing with cURL

### Register Admin

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@example.com",
    "password": "admin123",
    "role": "admin"
  }'
```

### Create Event

```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN" \
  -d '{
    "title": "Tech Symposium 2024",
    "description": "Annual technology symposium",
    "date": "2024-03-15T09:00:00Z"
  }'
```

### Register Student for Event

```bash
curl -X POST http://localhost:5000/api/register/EVENT_ID \
  -H "Authorization: Bearer YOUR_STUDENT_TOKEN"
```

---

**For complete setup and deployment instructions, see README.md**
