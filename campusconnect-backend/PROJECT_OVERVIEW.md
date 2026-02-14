# CampusConnect Lite Backend - Complete Project Overview

## 📁 Complete File Structure

```
campusconnect-backend/
├── config/
│   └── database.js              # MongoDB connection configuration
├── controllers/
│   ├── adminController.js       # Admin dashboard & user management
│   ├── authController.js        # User registration & login
│   ├── eventController.js       # Event CRUD operations
│   └── registrationController.js # Event registration logic
├── middleware/
│   ├── auth.js                  # JWT authentication & role authorization
│   └── errorHandler.js          # Global error handling
├── models/
│   ├── User.js                  # User schema with bcrypt hashing
│   ├── Event.js                 # Event schema
│   └── Registration.js          # Registration schema
├── routes/
│   ├── authRoutes.js            # Authentication endpoints
│   ├── eventRoutes.js           # Event endpoints
│   ├── registrationRoutes.js    # Registration endpoints
│   └── adminRoutes.js           # Admin endpoints
├── .env.example                 # Environment variables template
├── .gitignore                   # Git ignore rules
├── app.js                       # Fastify app configuration
├── server.js                    # Server entry point
├── package.json                 # Dependencies & scripts
├── render.yaml                  # Render deployment configuration
├── verify-setup.js              # Setup verification script
├── README.md                    # Main documentation
├── INSTALLATION.md              # Step-by-step installation guide
├── QUICKSTART.md                # Quick start guide
└── DEPLOYMENT.md                # Deployment checklist & guide
```

## 🚀 All Available Files

### Configuration Files
1. **config/database.js** - MongoDB connection with error handling
2. **.env.example** - Environment variables template
3. **render.yaml** - Render deployment configuration

### Models (Database Schemas)
1. **models/User.js**
   - Fields: name, email, password (hashed), role (student/admin)
   - Methods: comparePassword()
   - Hooks: Pre-save password hashing

2. **models/Event.js**
   - Fields: title, description, date, createdBy (ref to User)
   - Timestamps: createdAt, updatedAt

3. **models/Registration.js**
   - Fields: user (ref), event (ref)
   - Unique index on user+event combination
   - Timestamps: createdAt, updatedAt

### Controllers (Business Logic)
1. **controllers/authController.js**
   - register() - Create new user
   - login() - Authenticate user & return JWT
   - getMe() - Get current user info

2. **controllers/eventController.js**
   - getEvents() - List all events
   - getEvent() - Get single event
   - createEvent() - Create new event (Admin only)
   - updateEvent() - Update event (Admin only)
   - deleteEvent() - Delete event (Admin only)

3. **controllers/registrationController.js**
   - registerForEvent() - Student registers for event
   - getMyRegistrations() - Get student's registrations
   - getAllRegistrations() - Get all registrations (Admin)
   - getEventRegistrations() - Get registrations for specific event (Admin)
   - cancelRegistration() - Cancel registration (Student)

4. **controllers/adminController.js**
   - getDashboardStats() - Get statistics for admin dashboard
   - getAllUsers() - Get all users list

### Middleware
1. **middleware/auth.js**
   - protect() - Verify JWT token
   - authorize(...roles) - Check user role

2. **middleware/errorHandler.js**
   - Global error handler for all routes
   - Handles MongoDB errors, validation errors, etc.

### Routes (API Endpoints)
1. **routes/authRoutes.js** - `/api/auth`
   - POST /register
   - POST /login
   - GET /me

2. **routes/eventRoutes.js** - `/api/events`
   - GET /
   - GET /:id
   - POST / (Admin)
   - PUT /:id (Admin)
   - DELETE /:id (Admin)

3. **routes/registrationRoutes.js** - `/api/register`
   - POST /:eventId (Student)
   - GET /my-registrations (Student)
   - DELETE /:eventId (Student)

4. **routes/adminRoutes.js** - `/api/admin`
   - GET /stats (Admin)
   - GET /users (Admin)
   - GET /registrations (Admin)
   - GET /registrations/:eventId (Admin)

### Core Application Files
1. **app.js** - Fastify app setup with CORS and routes
2. **server.js** - Server startup and MongoDB connection
3. **package.json** - Dependencies and scripts

### Documentation Files
1. **README.md** - Complete project documentation
2. **INSTALLATION.md** - Detailed installation instructions
3. **QUICKSTART.md** - Quick start guide for developers
4. **DEPLOYMENT.md** - Deployment checklist and guide

### Utility Files
1. **verify-setup.js** - Automated setup verification script
2. **.gitignore** - Git ignore rules

## 📦 Dependencies

### Production Dependencies
```json
{
  "@fastify/cors": "^8.5.0",     // CORS middleware
  "bcrypt": "^5.1.1",            // Password hashing
  "dotenv": "^16.3.1",           // Environment variables
  "fastify": "^4.25.2",          // Web framework
  "jsonwebtoken": "^9.0.2",      // JWT authentication
  "mongoose": "^8.0.3"           // MongoDB ODM
}
```

### Development Dependencies
```json
{
  "nodemon": "^3.0.2"            // Auto-restart on file changes
}
```

## 🔐 Security Features

1. **Password Security**
   - bcrypt hashing with salt rounds of 10
   - Passwords never stored in plain text
   - Password field excluded from queries by default

2. **JWT Authentication**
   - Tokens expire in 24 hours
   - Secure token generation
   - Token verification on protected routes

3. **Role-Based Authorization**
   - Student role: Can view events and register
   - Admin role: Full CRUD on events, view all data
   - Middleware enforces role checks

4. **CORS Protection**
   - Configured for specific frontend origin
   - Credentials support enabled

5. **Error Handling**
   - Sensitive information not exposed in errors
   - Different error messages for development/production

## 🔄 API Workflow Examples

### User Registration & Login Flow
```
1. POST /api/auth/register → Create user account
2. POST /api/auth/login → Get JWT token
3. Use token in Authorization header for all subsequent requests
```

### Student Event Registration Flow
```
1. GET /api/events → View all events
2. POST /api/register/:eventId → Register for event
3. GET /api/register/my-registrations → View my registrations
4. DELETE /api/register/:eventId → Cancel registration
```

### Admin Event Management Flow
```
1. POST /api/events → Create event
2. GET /api/events → View all events
3. PUT /api/events/:id → Update event
4. GET /api/admin/registrations/:eventId → View event registrations
5. DELETE /api/events/:id → Delete event
```

### Admin Dashboard Flow
```
1. GET /api/admin/stats → Get dashboard statistics
2. GET /api/admin/users → View all users
3. GET /api/admin/registrations → View all registrations
```

## 🌐 Environment Variables

Required variables in `.env`:

```env
PORT=5000                        # Server port
MONGO_URI=mongodb+srv://...      # MongoDB connection string
JWT_SECRET=your-secret-key       # JWT signing key (min 32 chars)
FRONTEND_URL=http://localhost:3000  # Frontend origin for CORS
NODE_ENV=development             # Environment (development/production)
```

## 📊 Database Relationships

```
User (1) ←──→ (Many) Event
  │              │
  │              │
  └──→ Registration ←──┘
       (Many to Many)
```

- One User can create many Events (as admin)
- One User can have many Registrations (as student)
- One Event can have many Registrations
- Registration links User and Event (many-to-many)

## 🎯 Key Features

1. **Clean Architecture**
   - Modular folder structure
   - Separation of concerns
   - Easy to maintain and scale

2. **Production Ready**
   - Error handling
   - Input validation
   - Security best practices
   - Environment configuration

3. **Developer Friendly**
   - Clear documentation
   - Setup verification script
   - Comprehensive examples
   - Easy deployment

4. **Scalable**
   - MongoDB for flexible data
   - Fastify for high performance
   - Ready for horizontal scaling

## 🚀 Quick Commands

```bash
# Install dependencies
npm install

# Verify setup
node verify-setup.js

# Development mode
npm run dev

# Production mode
npm start

# Generate JWT secret
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## 📱 Integration with Frontend

### API Base URL
```javascript
const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000';
```

### Authentication Header
```javascript
headers: {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json'
}
```

### Example API Call
```javascript
const response = await fetch(`${API_URL}/api/events`, {
  headers: {
    'Authorization': `Bearer ${localStorage.getItem('token')}`
  }
});
```

## 🐛 Testing

### Manual Testing with cURL
See QUICKSTART.md for complete cURL examples

### Testing with Postman
1. Import collection
2. Set up environment variables
3. Test all endpoints
4. Verify role-based access

### Automated Testing (Future)
Consider adding:
- Jest for unit tests
- Supertest for API tests
- MongoDB Memory Server for test database

## 🎓 Learning Path

1. Start with INSTALLATION.md
2. Follow QUICKSTART.md
3. Test API endpoints
4. Read README.md for full details
5. Deploy using DEPLOYMENT.md

## 📝 License

MIT License - Free to use for learning and development

## 🤝 Contributing

This is a template project for learning purposes. Feel free to:
- Extend functionality
- Add new features
- Improve documentation
- Share with others

## 🌟 Next Steps

After setup:
1. Build a frontend (React/Vue/Angular)
2. Add email notifications
3. Implement file uploads
4. Add event categories
5. Create admin analytics
6. Implement search & filters
7. Add real-time notifications
8. Deploy to production

---

**Project Version:** 1.0.0
**Last Updated:** February 2026
**Node.js:** v18+
**MongoDB:** v6+
**Fastify:** v4+

For support and questions, refer to the documentation files or create an issue in your repository.
