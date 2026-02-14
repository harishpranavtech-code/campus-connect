# ⚡ Quick Start Guide

Get CampusConnect Lite backend running in 5 minutes!

## 🎯 Prerequisites

- Node.js 18+ installed
- MongoDB Atlas account (free tier)
- Git (optional)

---

## 🚀 5-Minute Setup

### Step 1: Install Dependencies (1 min)

```bash
cd campusconnect-backend
npm install
```

### Step 2: Setup Environment (2 min)

Create `.env` file:

```bash
cp .env.example .env
```

Edit `.env`:

```env
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/campusconnect?retryWrites=true&w=majority
JWT_SECRET=generate_a_random_string_minimum_32_characters_long
FRONTEND_URL=http://localhost:3000
```

**Get MongoDB URI:**
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create free cluster
3. Get connection string
4. Replace `<password>` with your password

**Generate JWT Secret:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Step 3: Start Server (1 min)

```bash
npm start
```

You should see:
```
✅ MongoDB Connected
🎓 CampusConnect Lite API Server
✅ Server running on port 5000
```

### Step 4: Test API (1 min)

**Health Check:**
```bash
curl http://localhost:5000/
```

**Register Admin:**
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

**Save the token from response!**

**Create Event (use your token):**
```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "Tech Symposium 2024",
    "description": "Annual technology symposium",
    "date": "2024-03-15T09:00:00Z"
  }'
```

---

## 📋 API Endpoints Quick Reference

### Authentication
- POST `/api/auth/register` - Register user
- POST `/api/auth/login` - Login
- GET `/api/auth/me` - Get current user

### Events (All authenticated)
- GET `/api/events` - List events
- GET `/api/events/:id` - Get event
- POST `/api/events` - Create (admin)
- PUT `/api/events/:id` - Update (admin)
- DELETE `/api/events/:id` - Delete (admin)

### Registrations (Student)
- POST `/api/register/:eventId` - Register for event
- GET `/api/register/my-registrations` - My registrations
- DELETE `/api/register/:eventId` - Cancel registration

### Admin
- GET `/api/admin/stats` - Dashboard stats
- GET `/api/admin/registrations` - All registrations
- GET `/api/admin/registrations/:eventId` - Event registrations

---

## 🎭 Test Scenario

### Create Complete Flow:

1. **Register Admin:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@test.com","password":"admin123","role":"admin"}'
```

Save admin token.

2. **Register Student:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Student","email":"student@test.com","password":"student123","role":"student"}'
```

Save student token.

3. **Admin Creates Event:**
```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{"title":"AI Workshop","description":"Learn AI basics","date":"2024-03-20T10:00:00Z"}'
```

Save event ID from response.

4. **Student Registers for Event:**
```bash
curl -X POST http://localhost:5000/api/register/EVENT_ID \
  -H "Authorization: Bearer STUDENT_TOKEN"
```

5. **Check Statistics:**
```bash
curl http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 🔧 Development Mode

Run with auto-reload:

```bash
npm run dev
```

---

## 🐛 Troubleshooting

### Server won't start

**Error: MongoDB connection failed**
```
✅ Solution: Check MONGO_URI in .env
- Verify username/password
- Ensure IP is whitelisted in MongoDB Atlas
```

**Error: Port already in use**
```
✅ Solution: Change PORT in .env or kill process:
lsof -ti:5000 | xargs kill -9
```

### Authentication errors

**Error: Invalid token**
```
✅ Solution: 
- Check if JWT_SECRET is set in .env
- Ensure token is sent in header: "Authorization: Bearer TOKEN"
```

---

## 📚 Next Steps

1. **Read Full Documentation:**
   - `README.md` - Complete guide
   - `API_DOCUMENTATION.md` - All endpoints
   - `DEPLOYMENT_GUIDE.md` - Deploy to Render

2. **Deploy to Production:**
   - Follow `DEPLOYMENT_GUIDE.md`
   - Deploy on Render (free tier available)

3. **Build Frontend:**
   - Connect to this API
   - Use the endpoints above

---

## 💡 Pro Tips

1. **Use Environment Variables:**
   - Never hardcode secrets
   - Use different .env for dev/prod

2. **Test with Postman:**
   - Import the Postman collection (if provided)
   - Save environment variables

3. **Monitor Logs:**
   - Check server console for errors
   - MongoDB Atlas has query monitoring

4. **Security:**
   - Use strong passwords
   - Change JWT_SECRET for production
   - Enable MongoDB IP whitelist in production

---

## 🎉 You're Ready!

Your backend is running at: `http://localhost:5000`

**Need help?**
- Check `README.md` for detailed info
- Review `API_DOCUMENTATION.md` for endpoint details
- See `DEPLOYMENT_GUIDE.md` for production deployment

Happy coding! 🚀
