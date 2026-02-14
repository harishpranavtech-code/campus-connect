# Deployment Checklist for Render

## Pre-Deployment Checklist

### 1. Code Preparation
- [ ] All files are committed to Git repository
- [ ] `.env` file is in `.gitignore`
- [ ] `node_modules/` is in `.gitignore`
- [ ] Package.json has correct start script: `"start": "node server.js"`
- [ ] All dependencies are in package.json
- [ ] Code has been tested locally

### 2. MongoDB Setup
- [ ] MongoDB Atlas cluster created
- [ ] Database user created with strong password
- [ ] Network access configured (0.0.0.0/0 for Render)
- [ ] Connection string obtained
- [ ] Test connection locally

### 3. Environment Variables Ready
- [ ] PORT (usually 5000)
- [ ] MONGO_URI (MongoDB Atlas connection string)
- [ ] JWT_SECRET (strong, random 32+ character string)
- [ ] FRONTEND_URL (your frontend domain)
- [ ] NODE_ENV=production

---

## Deployment Steps on Render

### Step 1: Create Web Service
1. Log in to [Render Dashboard](https://dashboard.render.com/)
2. Click "New +" button
3. Select "Web Service"
4. Connect your Git repository (GitHub/GitLab/Bitbucket)

### Step 2: Configure Service
```
Name: campusconnect-backend
Region: Select closest to your users
Branch: main
Root Directory: (leave blank)
Runtime: Node
Build Command: npm install
Start Command: npm start
```

### Step 3: Add Environment Variables
Go to "Environment" tab and add:

```
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/campusconnect
JWT_SECRET=your-generated-secret-key
FRONTEND_URL=https://your-frontend.com
NODE_ENV=production
```

### Step 4: Deploy
1. Click "Create Web Service"
2. Wait for build to complete (5-10 minutes)
3. Check deployment logs for errors

### Step 5: Verify Deployment
Test your API:
```bash
curl https://your-service-name.onrender.com
```

Expected response:
```json
{
  "success": true,
  "message": "CampusConnect Lite API is running",
  "version": "1.0.0"
}
```

---

## Post-Deployment Checklist

### 1. API Testing
- [ ] Health check endpoint works (`/`)
- [ ] User registration works (`/api/auth/register`)
- [ ] User login works (`/api/auth/login`)
- [ ] Protected routes require authentication
- [ ] Admin routes reject student tokens
- [ ] Student routes reject admin actions

### 2. Database Verification
- [ ] Users are being created in MongoDB
- [ ] Events are being created
- [ ] Registrations are working
- [ ] Relationships (refs) are populated correctly

### 3. Security Checks
- [ ] Passwords are hashed (not plain text in DB)
- [ ] JWT tokens expire correctly (24 hours)
- [ ] CORS is configured for your frontend
- [ ] Error messages don't expose sensitive info
- [ ] Environment variables are not exposed

### 4. Performance
- [ ] Response times are acceptable
- [ ] Database queries are optimized
- [ ] No memory leaks detected

---

## Common Issues and Solutions

### Issue: "Application failed to respond"
**Solution:** Check that:
- Port is set to process.env.PORT
- Server is listening on '0.0.0.0'
- Start command is correct

### Issue: "MongoDB connection failed"
**Solution:** 
- Verify MONGO_URI is correct
- Check MongoDB Atlas IP whitelist (add 0.0.0.0/0)
- Ensure database user has correct permissions

### Issue: "JWT token invalid"
**Solution:**
- Ensure JWT_SECRET is set in environment variables
- Check token format: "Bearer <token>"
- Verify token hasn't expired

### Issue: "CORS errors from frontend"
**Solution:**
- Update FRONTEND_URL in environment variables
- Ensure CORS is properly configured in app.js
- Check that credentials are set to true

---

## Monitoring

### Check Logs
1. Go to your service in Render dashboard
2. Click on "Logs" tab
3. Monitor for errors or warnings

### Set Up Alerts
1. Go to "Settings" in Render
2. Configure notification email
3. Set up deployment notifications

### Monitor Database
1. Log in to MongoDB Atlas
2. Check "Metrics" tab
3. Monitor connection count
4. Check storage usage

---

## Updating Your Deployment

### Method 1: Auto-Deploy (Recommended)
1. Push changes to your Git repository
2. Render automatically detects and deploys

### Method 2: Manual Deploy
1. Go to Render dashboard
2. Click "Manual Deploy"
3. Select branch to deploy

---

## Rollback Procedure

If deployment fails:
1. Go to Render dashboard
2. Click on "Events" tab
3. Find previous successful deployment
4. Click "Rollback" next to it

---

## Production Best Practices

### 1. Database Backups
- [ ] Enable automatic backups in MongoDB Atlas
- [ ] Test restore procedure
- [ ] Document backup schedule

### 2. Monitoring
- [ ] Set up error logging (e.g., Sentry)
- [ ] Monitor API response times
- [ ] Track database performance
- [ ] Set up uptime monitoring

### 3. Security
- [ ] Regularly update dependencies: `npm audit`
- [ ] Use strong JWT secrets (32+ characters)
- [ ] Implement rate limiting (future)
- [ ] Regular security audits

### 4. Scaling
- [ ] Monitor resource usage
- [ ] Upgrade Render plan if needed
- [ ] Consider database indexing
- [ ] Implement caching if necessary

---

## Environment-Specific Settings

### Development
```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/campusconnect
JWT_SECRET=dev-secret-key
FRONTEND_URL=http://localhost:3000
```

### Production (Render)
```env
NODE_ENV=production
PORT=5000
MONGO_URI=mongodb+srv://...
JWT_SECRET=strong-production-secret
FRONTEND_URL=https://your-frontend.com
```

---

## Support Resources

- [Render Documentation](https://render.com/docs)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Fastify Documentation](https://www.fastify.io/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

## Contact

For deployment issues:
1. Check Render status page
2. Review deployment logs
3. Check MongoDB Atlas status
4. Contact Render support if needed

---

**Last Updated:** 2024-01-15
**Version:** 1.0.0
