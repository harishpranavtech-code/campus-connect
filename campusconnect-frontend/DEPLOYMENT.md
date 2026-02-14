# 🚀 Vercel Deployment Guide

Complete step-by-step guide to deploy CampusConnect Lite frontend on Vercel.

---

## 📋 Prerequisites

- ✅ GitHub account
- ✅ Vercel account (sign up with GitHub)
- ✅ Backend deployed and accessible (e.g., on Render)
- ✅ Code pushed to GitHub repository

---

## 🐙 Step 1: Prepare GitHub Repository

### 1.1 Initialize Git (if not already)

```bash
cd campusconnect-frontend
git init
```

### 1.2 Verify .gitignore

Ensure `.gitignore` includes:

```
node_modules/
.next/
.env*.local
.vercel
```

### 1.3 Commit and Push

```bash
git add .
git commit -m "Ready for deployment"
```

Create repository on GitHub, then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/campusconnect-frontend.git
git branch -M main
git push -u origin main
```

---

## 🌐 Step 2: Create Vercel Account

1. Go to [vercel.com](https://vercel.com)
2. Click **"Sign Up"**
3. Choose **"Continue with GitHub"**
4. Authorize Vercel to access your repositories

---

## 📦 Step 3: Import Project

### 3.1 Import from GitHub

1. From Vercel dashboard, click **"Add New..."**
2. Select **"Project"**
3. Click **"Import Git Repository"**
4. Find and select `campusconnect-frontend`
5. Click **"Import"**

### 3.2 Configure Project

**Project Name:**
- Name: `campusconnect-frontend` (or any name)
- Can be changed later

**Framework Preset:**
- Vercel should auto-detect **Next.js**
- If not, select it manually

**Root Directory:**
- Leave as `.` (root)

**Build and Output Settings:**
- Build Command: `npm run build` (default)
- Output Directory: `.next` (default)
- Install Command: `npm install` (default)

✅ Keep all default settings

---

## 🔐 Step 4: Add Environment Variables

**Critical Step:** Add your backend API URL

### In Vercel Dashboard:

1. Scroll to **"Environment Variables"** section
2. Add variable:
   - **Name:** `NEXT_PUBLIC_API_URL`
   - **Value:** Your backend API URL
   - **Example:** `https://campusconnect-backend.onrender.com/api`

**Important Notes:**
- Include `/api` at the end
- Use HTTPS in production
- Must start with `NEXT_PUBLIC_` to be accessible in browser

### Example Values:

**If backend on Render:**
```
NEXT_PUBLIC_API_URL=https://your-app.onrender.com/api
```

**If backend elsewhere:**
```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api
```

---

## 🚀 Step 5: Deploy

1. Click **"Deploy"** button
2. Wait for deployment (usually 2-3 minutes)

**Deployment Process:**
- ⏳ Installing dependencies
- ⏳ Building Next.js application
- ⏳ Optimizing production build
- ✅ Deployment ready

---

## 🎉 Step 6: Access Your App

Once deployed, you'll get:

**Production URL:**
```
https://campusconnect-frontend.vercel.app
```

Or custom domain:
```
https://your-custom-domain.com
```

### Test Your Deployment

1. Open the URL
2. Register a new account
3. Login
4. Test dashboard features

---

## 🔄 Step 7: Update Backend CORS

**Important:** Update your backend to allow your Vercel URL

### In Backend (Render):

1. Go to backend environment variables
2. Update `FRONTEND_URL`:
   ```
   FRONTEND_URL=https://campusconnect-frontend.vercel.app
   ```
3. Redeploy backend if needed

---

## 🔧 Step 8: Configure Custom Domain (Optional)

### 8.1 Add Domain in Vercel

1. Go to project **Settings**
2. Click **"Domains"**
3. Add your domain
4. Follow DNS configuration instructions

### 8.2 Update DNS

Add records in your domain provider:
- Type: `A` or `CNAME`
- Follow Vercel's specific instructions

---

## 🔄 Continuous Deployment

Vercel automatically redeploys on git push!

```bash
# Make changes
git add .
git commit -m "Update feature"
git push origin main

# Vercel automatically deploys! ✨
```

### Disable Auto-Deploy (Optional)

1. Go to **Settings** → **Git**
2. Toggle **"Production Branch"** off
3. Deploy manually from dashboard

---

## 📊 Step 9: Monitor Deployment

### View Logs

1. Go to **Deployments** tab
2. Click on latest deployment
3. View build logs and runtime logs

### Check Metrics

- **Functions:** API routes usage
- **Analytics:** Page views (if enabled)
- **Speed Insights:** Performance metrics

---

## 🐛 Troubleshooting

### Build Fails

**Error: Dependencies failed to install**

Solution:
```bash
# Locally test build
npm run build

# If it works locally, check:
# 1. Node version in package.json
# 2. All dependencies listed
```

**Error: Environment variables not found**

Solution:
- Verify `NEXT_PUBLIC_API_URL` is set in Vercel
- Redeploy after adding variables

### Runtime Errors

**Error: Cannot connect to API**

Solutions:
1. Check API URL is correct
2. Verify backend is running
3. Check backend CORS settings
4. View browser console for details

**Error: 401 Unauthorized**

Solutions:
1. Clear browser localStorage
2. Register new account
3. Check backend authentication

### Performance Issues

**Solution:**
1. Enable Vercel Analytics
2. Check build output size
3. Optimize images
4. Use Next.js Image component

---

## 🔒 Security Checklist

Before going live:

- ✅ HTTPS enabled (Vercel provides free SSL)
- ✅ Environment variables set correctly
- ✅ Backend CORS configured for Vercel domain
- ✅ No sensitive data in client-side code
- ✅ API endpoints are secured with JWT

---

## 🚀 Post-Deployment

### 1. Test All Features

- [ ] User registration
- [ ] User login
- [ ] Student dashboard
- [ ] Admin dashboard
- [ ] Event creation
- [ ] Event registration
- [ ] Event editing
- [ ] Event deletion

### 2. Update Documentation

Update README with production URL:
```markdown
Live Demo: https://campusconnect-frontend.vercel.app
```

### 3. Share with Users

Your app is live! Share the URL:
```
https://campusconnect-frontend.vercel.app
```

---

## 🎛️ Advanced Configuration

### Custom Build Command

In Vercel settings, you can customize:

```bash
# Example: Build with specific Node version
NODE_VERSION=18 npm run build
```

### Environment-Specific Variables

Vercel supports:
- **Production:** For `main` branch
- **Preview:** For pull requests
- **Development:** Local only

Add different values for each environment.

### Edge Functions

Upgrade to Edge Functions for better performance:

1. Move API routes to edge runtime
2. Configure in Next.js config
3. Redeploy

---

## 📱 Preview Deployments

Vercel creates preview deployments for branches:

**Feature Branch:**
```bash
git checkout -b new-feature
git push origin new-feature
```

Vercel auto-creates preview URL:
```
https://campusconnect-frontend-git-new-feature.vercel.app
```

---

## 🔄 Rollback

Need to rollback?

1. Go to **Deployments**
2. Find previous successful deployment
3. Click **"..."** → **"Promote to Production"**

---

## 💡 Pro Tips

1. **Use Vercel CLI:**
   ```bash
   npm i -g vercel
   vercel login
   vercel deploy
   ```

2. **Environment Variables:**
   - Set different values per environment
   - Use Vercel dashboard for sensitive data

3. **Build Time:**
   - First deploy: ~3 minutes
   - Subsequent: ~1-2 minutes

4. **Caching:**
   - Vercel caches dependencies
   - Builds are faster after first deploy

5. **Custom Domains:**
   - Free SSL certificates
   - Automatic HTTPS redirect
   - No configuration needed

---

## 📞 Support Resources

- **Vercel Docs:** https://vercel.com/docs
- **Next.js Docs:** https://nextjs.org/docs
- **Vercel Status:** https://www.vercel-status.com/
- **Community:** https://github.com/vercel/vercel/discussions

---

## 🎉 Success Checklist

- ✅ Code pushed to GitHub
- ✅ Project imported to Vercel
- ✅ Environment variables set
- ✅ Deployment successful
- ✅ App is live and accessible
- ✅ Backend CORS configured
- ✅ All features tested
- ✅ Custom domain (optional)

---

## 🎊 Congratulations!

Your CampusConnect Lite frontend is now live on Vercel!

**Your URLs:**
- Production: `https://your-app.vercel.app`
- Backend: `https://your-backend.onrender.com`

**Next Steps:**
1. Share with users
2. Monitor analytics
3. Gather feedback
4. Iterate and improve

---

**Deployed with ❤️ on Vercel**
