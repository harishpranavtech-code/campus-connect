# CampusConnect Lite - Backend API

A production-ready, role-based college event management system built with Node.js, Fastify, and MongoDB.

## 🚀 Features

- **JWT Authentication** - Secure token-based authentication
- **Role-based Authorization** - Admin and Student roles with different permissions
- **Event Management** - Create, read, update, and delete events
- **Event Registration** - Students can register for events
- **Admin Dashboard** - Statistics and analytics
- **Production Ready** - Error handling, validation, and logging

## 🛠️ Tech Stack

- **Runtime:** Node.js (v18+)
- **Framework:** Fastify
- **Database:** MongoDB (Mongoose ODM)
- **Authentication:** JWT (jsonwebtoken)
- **Password Hashing:** bcrypt
- **Environment Variables:** dotenv
- **CORS:** @fastify/cors

## 📁 Project Structure

```
campusconnect-backend/
├── config/
│   └── database.js          # MongoDB connection configuration
├── controllers/
│   ├── authController.js    # Authentication logic
│   ├── eventController.js   # Event CRUD operations
│   ├── registrationController.js  # Event registration logic
│   └── dashboardController.js     # Admin statistics
├── middleware/
│   ├── authenticate.js      # JWT verification middleware
│   └── authorize.js         # Role-based authorization
├── models/
│   ├── User.js             # User model (Student/Admin)
│   ├── Event.js            # Event model
│   └── Registration.js     # Event registration model
├── routes/
│   ├── authRoutes.js       # Authentication routes
│   ├── eventRoutes.js      # Event routes
│   ├── registrationRoutes.js  # Registration routes
│   └── adminRoutes.js      # Admin routes
├── .env.example            # Environment variables template
├── .gitignore             # Git ignore file
├── app.js                 # Fastify app configuration
├── server.js              # Server entry point
└── package.json           # Dependencies and scripts
```

## 🔧 Installation

### Prerequisites

- Node.js (v18 or higher)
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

### Step 1: Clone or Download

```bash
# If using git
git clone <repository-url>
cd campusconnect-backend

# Or simply extract the folder if downloaded
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Environment Setup

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit `.env` with your actual values:

```env
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/campusconnect?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_minimum_32_characters_long
FRONTEND_URL=http://localhost:3000
```

**Important:**
- Replace `username:password` with your MongoDB Atlas credentials
- Replace `cluster` with your actual cluster name
- Generate a strong JWT_SECRET (recommended: 32+ characters)

### Step 4: Run the Server

**Development Mode (with auto-reload):**
```bash
npm run dev
```

**Production Mode:**
```bash
npm start
```

The server will start on `http://localhost:5000`

## 📊 Database Setup

### MongoDB Atlas (Recommended for Production)

1. **Create Account:** Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. **Create Cluster:** Create a free M0 cluster
3. **Create Database User:**
   - Go to Database Access
   - Add new database user
   - Choose password authentication
   - Save username and password
4. **Whitelist IP:**
   - Go to Network Access
   - Add IP Address
   - Allow access from anywhere (0.0.0.0/0) for development
5. **Get Connection String:**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database user password
   - Replace `myFirstDatabase` with `campusconnect`

## 🔐 API Endpoints

### Authentication Routes

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login user |
| GET | `/api/auth/me` | Private | Get current user |

### Event Routes

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/events` | Private | Get all events |
| GET | `/api/events/:id` | Private | Get single event |
| POST | `/api/events` | Admin | Create new event |
| PUT | `/api/events/:id` | Admin | Update event |
| DELETE | `/api/events/:id` | Admin | Delete event |

### Registration Routes

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/register/:eventId` | Student | Register for event |
| GET | `/api/register/my-registrations` | Student | Get my registrations |
| DELETE | `/api/register/:eventId` | Student | Cancel registration |

### Admin Routes

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/admin/stats` | Admin | Get dashboard statistics |
| GET | `/api/admin/registrations` | Admin | Get all registrations |
| GET | `/api/admin/registrations/:eventId` | Admin | Get event registrations |

## 📝 API Usage Examples

### 1. Register a New User

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123",
    "role": "student"
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "...",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "student"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 2. Login

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### 3. Create Event (Admin Only)

```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "title": "Tech Symposium 2024",
    "description": "Annual technology symposium",
    "date": "2024-03-15T09:00:00Z"
  }'
```

### 4. Register for Event (Student)

```bash
curl -X POST http://localhost:5000/api/register/EVENT_ID \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### 5. Get Admin Statistics

```bash
curl -X GET http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 🚢 Deployment on Render

### Step 1: Prepare Your Code

1. Ensure your code is in a GitHub repository
2. Make sure `.env` is in `.gitignore` (it should be by default)
3. Commit and push all changes:

```bash
git add .
git commit -m "Ready for deployment"
git push origin main
```

### Step 2: Create Render Account

1. Go to [Render.com](https://render.com)
2. Sign up using GitHub

### Step 3: Create New Web Service

1. Click **"New +"** → **"Web Service"**
2. Connect your GitHub repository
3. Select the repository containing your backend code

### Step 4: Configure Web Service

**Basic Settings:**
- **Name:** `campusconnect-backend` (or any name)
- **Region:** Choose closest to your users
- **Branch:** `main`
- **Root Directory:** Leave empty (or specify if in subdirectory)
- **Runtime:** `Node`
- **Build Command:** `npm install`
- **Start Command:** `npm start`

**Instance Type:**
- Select **"Free"** for testing
- Upgrade to **"Starter"** ($7/month) for production

### Step 5: Add Environment Variables

In the **Environment** section, add these variables:

| Key | Value |
|-----|-------|
| `NODE_ENV` | `production` |
| `PORT` | `10000` (Render uses this by default) |
| `MONGO_URI` | Your MongoDB Atlas connection string |
| `JWT_SECRET` | Your secret key (minimum 32 characters) |
| `FRONTEND_URL` | Your frontend URL (e.g., `https://your-frontend.vercel.app`) |

**Important:** 
- Click **"Add"** after each variable
- Use **"Generate"** button for JWT_SECRET if needed

### Step 6: Deploy

1. Click **"Create Web Service"**
2. Render will automatically:
   - Clone your repository
   - Install dependencies
   - Start your server
3. Wait for deployment (usually 2-5 minutes)

### Step 7: Get Your API URL

Once deployed, Render provides a URL like:
```
https://campusconnect-backend.onrender.com
```

### Step 8: Test Your Deployment

Test the health endpoint:
```bash
curl https://campusconnect-backend.onrender.com/
```

You should see:
```json
{
  "success": true,
  "message": "CampusConnect Lite API is running",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 🔒 Security Best Practices

1. **JWT_SECRET:** Use a strong, random secret (32+ characters)
2. **MongoDB:** Use strong passwords and whitelist specific IPs in production
3. **CORS:** Update `FRONTEND_URL` to your actual frontend domain
4. **Environment Variables:** Never commit `.env` to git
5. **HTTPS:** Render provides free SSL certificates automatically

## 🐛 Troubleshooting

### Server won't start

**Check MongoDB connection:**
```bash
# Verify MONGO_URI is correct
# Check MongoDB Atlas network access
# Ensure database user has correct permissions
```

### "Module not found" errors

```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### CORS errors

```bash
# Verify FRONTEND_URL in .env matches your frontend
# Check CORS configuration in app.js
```

### Deployment fails on Render

1. Check build logs in Render dashboard
2. Verify all environment variables are set
3. Ensure `package.json` has correct start script
4. Check Node.js version compatibility

## 📚 Additional Resources

- [Fastify Documentation](https://www.fastify.io/docs/latest/)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Render Deployment Guide](https://render.com/docs)
- [JWT Best Practices](https://jwt.io/introduction)

## 🤝 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review Render deployment logs
3. Verify environment variables are set correctly
4. Check MongoDB Atlas connection

## 📄 License

ISC License - Feel free to use this project for learning and development.

---

**Built with ❤️ for CampusConnect Lite**
