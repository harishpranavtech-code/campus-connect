# 🚀 Deployment Guide - Render.com

Complete step-by-step guide to deploy CampusConnect Lite backend on Render.

## 📋 Prerequisites

Before starting deployment:

- ✅ GitHub account
- ✅ MongoDB Atlas account (free tier available)
- ✅ Code pushed to GitHub repository
- ✅ Render.com account (sign up with GitHub)

---

## 🗄️ Step 1: Setup MongoDB Atlas

### 1.1 Create MongoDB Atlas Account

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register)
2. Sign up with Google/GitHub or email
3. Complete the registration

### 1.2 Create a Cluster

1. Click **"Build a Database"**
2. Choose **"M0 Free"** tier
3. Select a cloud provider (AWS recommended)
4. Choose region closest to your users
5. Name your cluster (e.g., `campusconnect-cluster`)
6. Click **"Create"**
7. Wait 1-3 minutes for cluster creation

### 1.3 Create Database User

1. Go to **"Database Access"** (left sidebar)
2. Click **"Add New Database User"**
3. Choose **"Password"** authentication
4. Set username: `campusconnect_user`
5. Click **"Autogenerate Secure Password"** (save this!)
6. Under **"Database User Privileges"**, select **"Read and write to any database"**
7. Click **"Add User"**

**Important:** Save your username and password securely!

### 1.4 Whitelist IP Addresses

1. Go to **"Network Access"** (left sidebar)
2. Click **"Add IP Address"**
3. Click **"Allow Access from Anywhere"** (0.0.0.0/0)
4. Click **"Confirm"**

**Note:** For production, restrict to Render's IP ranges

### 1.5 Get Connection String

1. Go to **"Database"** (left sidebar)
2. Click **"Connect"** on your cluster
3. Choose **"Connect your application"**
4. Select **"Node.js"** and version **"4.1 or later"**
5. Copy the connection string, it looks like:
   ```
   mongodb+srv://campusconnect_user:<password>@campusconnect-cluster.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```
6. Replace `<password>` with your actual password
7. Add database name before the `?`:
   ```
   mongodb+srv://campusconnect_user:YOUR_PASSWORD@campusconnect-cluster.xxxxx.mongodb.net/campusconnect?retryWrites=true&w=majority
   ```

**Save this connection string - you'll need it for Render!**

---

## 🐙 Step 2: Prepare GitHub Repository

### 2.1 Create GitHub Repository

If you haven't already:

```bash
# Initialize git in your project
cd campusconnect-backend
git init

# Create .gitignore (already provided)
# Verify .env is in .gitignore
cat .gitignore | grep .env

# Add all files
git add .

# Commit
git commit -m "Initial commit: CampusConnect Lite Backend"

# Create repository on GitHub (via web interface)
# Then connect and push:
git remote add origin https://github.com/YOUR_USERNAME/campusconnect-backend.git
git branch -M main
git push -u origin main
```

### 2.2 Verify Repository Contents

Ensure your repository has:
- ✅ All source code files
- ✅ `package.json` with dependencies
- ✅ `.gitignore` (excluding node_modules and .env)
- ✅ `README.md`
- ❌ NO `.env` file (should be ignored)
- ❌ NO `node_modules` folder

---

## 🌐 Step 3: Deploy on Render

### 3.1 Create Render Account

1. Go to [Render.com](https://render.com)
2. Click **"Get Started"**
3. Sign up with GitHub
4. Authorize Render to access your repositories

### 3.2 Create New Web Service

1. From Render dashboard, click **"New +"**
2. Select **"Web Service"**
3. Click **"Connect a repository"**
4. If your repo isn't listed, click **"Configure account"**
5. Select your `campusconnect-backend` repository
6. Click **"Connect"**

### 3.3 Configure Web Service

**Name & Region:**
- **Name:** `campusconnect-backend` (or any unique name)
- **Region:** Select closest to your users (e.g., Oregon USA, Frankfurt EU)

**Branch:**
- **Branch:** `main` (or your default branch)

**Root Directory:**
- Leave empty (unless your code is in a subdirectory)

**Runtime:**
- **Runtime:** `Node`

**Build Command:**
```bash
npm install
```

**Start Command:**
```bash
npm start
```

**Instance Type:**
- For testing: Select **"Free"**
  - ⚠️ Free tier spins down after 15 minutes of inactivity
  - Cold starts take 30-60 seconds
- For production: Select **"Starter"** ($7/month)
  - Always on
  - Better performance
  - 512 MB RAM

### 3.4 Add Environment Variables

Scroll to **"Environment Variables"** section and add:

| Key | Value | Example |
|-----|-------|---------|
| `NODE_ENV` | `production` | `production` |
| `MONGO_URI` | Your MongoDB Atlas connection string | `mongodb+srv://user:pass@cluster.mongodb.net/campusconnect?retryWrites=true&w=majority` |
| `JWT_SECRET` | Generate a strong secret (32+ chars) | `your_super_secret_jwt_key_minimum_32_characters_long_abc123xyz` |
| `FRONTEND_URL` | Your frontend URL | `https://your-frontend.vercel.app` |

**How to add:**
1. Click **"Add Environment Variable"**
2. Enter key and value
3. Click **"Add"** button
4. Repeat for all variables

**Generate JWT_SECRET:**
```bash
# On your computer, run:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3.5 Deploy

1. Click **"Create Web Service"**
2. Render will automatically:
   - Pull your code from GitHub
   - Install dependencies (`npm install`)
   - Start your server (`npm start`)

**Deployment Progress:**
- Watch logs in real-time
- Deployment typically takes 2-5 minutes
- You'll see:
  - Cloning repository
  - Installing dependencies
  - Starting server
  - MongoDB connection success

### 3.6 Verify Deployment

Once deployed, you'll get a URL like:
```
https://campusconnect-backend.onrender.com
```

**Test it:**

1. **Health Check:**
```bash
curl https://campusconnect-backend.onrender.com/
```

Expected response:
```json
{
  "success": true,
  "message": "CampusConnect Lite API is running",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

2. **Register a User:**
```bash
curl -X POST https://campusconnect-backend.onrender.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "password123",
    "role": "student"
  }'
```

---

## 🔧 Step 4: Update Frontend Configuration

Update your frontend to use the Render URL:

```javascript
// In your frontend .env or config
REACT_APP_API_URL=https://campusconnect-backend.onrender.com
```

---

## 📊 Step 5: Monitor Your Application

### 5.1 View Logs

1. Go to your Render dashboard
2. Click on your service
3. Go to **"Logs"** tab
4. View real-time logs

### 5.2 Check Metrics

1. Go to **"Metrics"** tab
2. Monitor:
   - CPU usage
   - Memory usage
   - Request count
   - Response times

### 5.3 Set Up Alerts (Optional)

1. Go to **"Settings"**
2. Scroll to **"Notifications"**
3. Add email for deployment notifications

---

## 🔄 Step 6: Continuous Deployment

Render automatically redeploys when you push to GitHub:

```bash
# Make changes to your code
git add .
git commit -m "Update feature"
git push origin main

# Render automatically detects and redeploys!
```

**Disable Auto-Deploy (Optional):**
1. Go to service **"Settings"**
2. Find **"Auto-Deploy"**
3. Toggle off if you want manual deployments

**Manual Deploy:**
1. Click **"Manual Deploy"**
2. Select **"Deploy latest commit"**

---

## 🐛 Troubleshooting

### Build Fails

**Check:**
1. View build logs in Render
2. Verify `package.json` has all dependencies
3. Ensure Node version compatibility

**Solution:**
```json
// Add to package.json
"engines": {
  "node": ">=18.0.0"
}
```

### MongoDB Connection Error

**Common Issues:**

1. **Wrong connection string:**
   - Verify password is correct (no special chars encoding)
   - Check username matches database user
   - Ensure database name is included

2. **IP not whitelisted:**
   - Go to MongoDB Atlas Network Access
   - Ensure 0.0.0.0/0 is whitelisted

3. **User permissions:**
   - Check user has "Read and write" privileges

### Application Crashes

**Check logs:**
1. Go to Render dashboard
2. Click **"Logs"**
3. Look for error messages

**Common fixes:**
- Verify all environment variables are set
- Check for typos in env variable names
- Ensure JWT_SECRET is set

### CORS Errors

**Update FRONTEND_URL:**
1. Go to Render environment variables
2. Update `FRONTEND_URL` to match your actual frontend
3. Save and redeploy

### Free Tier Cold Starts

Free tier services spin down after 15 minutes:

**Solutions:**
1. Upgrade to **Starter** tier ($7/month)
2. Use a service to ping your API every 10 minutes
3. Accept 30-60 second cold start delay

---

## 🔒 Security Checklist

Before going live:

- ✅ Strong JWT_SECRET (32+ characters, random)
- ✅ MongoDB user has strong password
- ✅ FRONTEND_URL set to actual domain (not localhost)
- ✅ Environment variables never committed to git
- ✅ HTTPS enabled (Render provides free SSL)
- ✅ CORS configured for specific frontend domain

---

## 💡 Performance Tips

### 1. Database Indexing

Already implemented in models:
- User email (unique index)
- Event date, createdBy
- Registration user+event compound index

### 2. Connection Pooling

Mongoose handles this automatically with the connection string options.

### 3. Caching (Future Enhancement)

Consider adding Redis for:
- Session storage
- Frequently accessed data
- Rate limiting

### 4. Monitoring

Use Render's built-in metrics or integrate:
- Sentry (error tracking)
- LogRocket (user monitoring)
- New Relic (APM)

---

## 📱 Connect Frontend

Once deployed, update your frontend:

```javascript
// .env.production
REACT_APP_API_URL=https://campusconnect-backend.onrender.com/api

// API calls example
const response = await fetch(`${process.env.REACT_APP_API_URL}/auth/login`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ email, password })
});
```

---

## 🎉 Success!

Your CampusConnect Lite backend is now live!

**Your API URLs:**
- Base: `https://campusconnect-backend.onrender.com`
- Health: `https://campusconnect-backend.onrender.com/`
- Auth: `https://campusconnect-backend.onrender.com/api/auth/*`
- Events: `https://campusconnect-backend.onrender.com/api/events`

**Next Steps:**
1. Test all endpoints
2. Deploy your frontend
3. Update frontend to use production API URL
4. Monitor logs and metrics
5. Set up error tracking (optional)

---

## 📞 Support

If you encounter issues:

1. **Check Render Logs:** Most issues are visible in logs
2. **Review MongoDB Connection:** Verify connection string
3. **Environment Variables:** Double-check all env vars
4. **GitHub Issues:** Review common issues in repository
5. **Render Support:** Use Render's community forum

---

**Congratulations on deploying your backend! 🎊**
