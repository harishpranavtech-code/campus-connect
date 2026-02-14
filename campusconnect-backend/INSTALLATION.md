# Installation Instructions - CampusConnect Lite Backend

Follow these step-by-step instructions to set up the backend on your local machine.

## Prerequisites Checklist

Before starting, ensure you have:

- ✅ **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- ✅ **npm** (comes with Node.js)
- ✅ **MongoDB Atlas account** (free) - [Sign up here](https://www.mongodb.com/cloud/atlas/register)
- ✅ **Git** (optional, for version control)
- ✅ **Code Editor** (VS Code recommended)

---

## Step-by-Step Installation

### Step 1: Verify Node.js Installation

Open terminal/command prompt and run:

```bash
node --version
```

Should show: `v18.x.x` or higher

```bash
npm --version
```

Should show: `9.x.x` or higher

---

### Step 2: Navigate to Project Directory

```bash
cd path/to/campusconnect-backend
```

---

### Step 3: Install Dependencies

```bash
npm install
```

This will install all required packages:
- fastify
- @fastify/cors
- mongoose
- bcrypt
- jsonwebtoken
- dotenv

**Expected output:**
```
added 150+ packages
```

**Time:** ~2-3 minutes depending on internet speed

---

### Step 4: Set Up MongoDB Atlas

#### 4.1 Create MongoDB Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign in or create account
3. Create a **FREE** M0 cluster
4. Choose cloud provider (AWS/Google Cloud/Azure)
5. Select region closest to you
6. Name your cluster (e.g., "campusconnect-cluster")
7. Click "Create Cluster" (takes 3-5 minutes)

#### 4.2 Create Database User

1. Go to **Database Access** in left sidebar
2. Click "Add New Database User"
3. Choose "Password" authentication
4. Username: `campusconnect_user`
5. Password: Generate secure password (save it!)
6. Database User Privileges: "Read and write to any database"
7. Click "Add User"

#### 4.3 Configure Network Access

1. Go to **Network Access** in left sidebar
2. Click "Add IP Address"
3. For development: Click "Allow Access from Anywhere" (0.0.0.0/0)
4. For production: Add your server's IP
5. Click "Confirm"

#### 4.4 Get Connection String

1. Go to **Databases** in left sidebar
2. Click "Connect" on your cluster
3. Choose "Connect your application"
4. Driver: Node.js, Version: 4.1 or later
5. Copy the connection string

It looks like:
```
mongodb+srv://campusconnect_user:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

**Important:** Replace `<password>` with your actual password!

---

### Step 5: Configure Environment Variables

#### 5.1 Create .env file

```bash
cp .env.example .env
```

Or manually create a file named `.env` in the project root.

#### 5.2 Generate JWT Secret

Run this command:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

This will output something like:
```
9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

Copy this value!

#### 5.3 Update .env file

Open `.env` in your code editor and fill in:

```env
PORT=5000
MONGO_URI=mongodb+srv://campusconnect_user:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/campusconnect?retryWrites=true&w=majority
JWT_SECRET=your-generated-secret-from-step-5.2
FRONTEND_URL=http://localhost:3000
NODE_ENV=development
```

**Replace:**
- `YOUR_PASSWORD` with your MongoDB password
- `cluster0.xxxxx` with your actual cluster details
- JWT_SECRET with generated secret from Step 5.2

---

### Step 6: Verify Setup

Run the verification script:

```bash
node verify-setup.js
```

You should see all green checkmarks ✅

If you see any red ❌, fix the issues before proceeding.

---

### Step 7: Start the Server

#### Development Mode (with auto-restart)

```bash
npm run dev
```

#### Production Mode

```bash
npm start
```

**Expected Output:**

```
MongoDB Connected: cluster0.xxxxx.mongodb.net
Server is running on port 5000
Environment: development
```

---

### Step 8: Test the API

#### Method 1: Browser

Open browser and go to:
```
http://localhost:5000
```

You should see:
```json
{
  "success": true,
  "message": "CampusConnect Lite API is running",
  "version": "1.0.0"
}
```

#### Method 2: cURL

```bash
curl http://localhost:5000
```

#### Method 3: Test Full Workflow

1. **Register an admin:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@college.edu",
    "password": "admin123",
    "role": "admin"
  }'
```

2. **Login:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@college.edu",
    "password": "admin123"
  }'
```

Save the `token` from the response!

3. **Create an event:**
```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "Orientation Day",
    "description": "Welcome new students",
    "date": "2024-09-01T09:00:00Z"
  }'
```

---

## Troubleshooting

### Issue: "Cannot connect to MongoDB"

**Symptoms:**
```
Error connecting to MongoDB: MongooseServerSelectionError
```

**Solutions:**

1. Check MONGO_URI in `.env`:
   - Ensure password is correct
   - No spaces in the connection string
   - Database name is included

2. Verify IP Whitelist in MongoDB Atlas:
   - Go to Network Access
   - Ensure 0.0.0.0/0 is added

3. Test connection:
   ```bash
   # Install MongoDB Compass
   # Paste your connection string
   # Click "Connect"
   ```

---

### Issue: "Port 5000 already in use"

**Symptoms:**
```
Error: listen EADDRINUSE: address already in use :::5000
```

**Solutions:**

1. Change port in `.env`:
   ```env
   PORT=5001
   ```

2. Or kill the process using port 5000:
   ```bash
   # On Mac/Linux:
   lsof -ti:5000 | xargs kill -9
   
   # On Windows:
   netstat -ano | findstr :5000
   taskkill /PID <PID> /F
   ```

---

### Issue: "Module not found"

**Symptoms:**
```
Error: Cannot find module 'fastify'
```

**Solution:**
```bash
# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

---

### Issue: ".env file not loaded"

**Symptoms:**
```
MONGO_URI is undefined
```

**Solutions:**

1. Ensure `.env` file exists in root directory
2. Check file is named exactly `.env` (not `.env.txt`)
3. Restart the server after editing `.env`
4. No quotes needed around values in `.env`

---

## Verification Checklist

After installation, verify:

- [ ] Server starts without errors
- [ ] MongoDB connection successful
- [ ] Health check endpoint works
- [ ] User registration works
- [ ] User login returns token
- [ ] Protected routes require authentication
- [ ] Admin routes enforce role check

---

## Next Steps

1. ✅ **Read API Documentation**
   - See `API_DOCUMENTATION.md`
   - Test all endpoints

2. ✅ **Set Up Frontend**
   - Configure API_URL to `http://localhost:5000`
   - Implement authentication flow

3. ✅ **Deploy to Production**
   - See `DEPLOYMENT.md`
   - Follow Render deployment guide

4. ✅ **Add More Features**
   - Implement email notifications
   - Add file uploads for events
   - Create event categories

---

## Useful Commands

### Start Server
```bash
npm start          # Production mode
npm run dev        # Development mode with auto-restart
```

### Verify Setup
```bash
node verify-setup.js
```

### MongoDB Shell (if installed locally)
```bash
mongosh "your-connection-string"
```

### Check Logs
```bash
# Logs are printed to console
# For production, consider logging to file
```

### Update Dependencies
```bash
npm update
npm audit fix
```

---

## Development Tools

### Recommended VS Code Extensions

1. **REST Client** - Test API from VS Code
2. **MongoDB for VS Code** - Browse database
3. **ESLint** - Code quality
4. **Prettier** - Code formatting

### Recommended Desktop Apps

1. **Postman** - API testing
2. **MongoDB Compass** - Database GUI
3. **Insomnia** - Alternative API client

---

## Getting Help

If you're stuck:

1. Check error messages carefully
2. Review the troubleshooting section
3. Ensure all steps were followed
4. Check MongoDB Atlas status
5. Verify environment variables

---

## Installation Summary

Total time: ~15-20 minutes

1. ✅ Install Node.js (5 min)
2. ✅ Set up MongoDB Atlas (5 min)
3. ✅ Configure environment (3 min)
4. ✅ Install dependencies (2 min)
5. ✅ Start and test (5 min)

---

**Congratulations! Your CampusConnect Lite backend is now running! 🎉**

For detailed API usage, see `API_DOCUMENTATION.md`
For deployment, see `DEPLOYMENT.md`
For quick testing, see `QUICKSTART.md`
