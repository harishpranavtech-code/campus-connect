# ⚡ Quick Start Guide - Frontend

Get CampusConnect Lite frontend running in 5 minutes!

## 📋 Prerequisites

- Node.js 18+ installed
- Backend API running on `http://localhost:5000`
- npm or yarn

---

## 🚀 5-Minute Setup

### Step 1: Install Dependencies (2 min)

```bash
cd campusconnect-frontend
npm install
```

### Step 2: Configure Environment (1 min)

Create `.env.local`:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### Step 3: Start Development Server (1 min)

```bash
npm run dev
```

Open http://localhost:3000

### Step 4: Test the App (1 min)

1. **Register:** Click "Register" → Fill form → Create account
2. **Login:** Use your credentials
3. **Dashboard:** You'll be redirected based on your role
   - Student → `/student/dashboard`
   - Admin → `/admin/dashboard`

---

## 🎯 Quick Test Flow

### As Student:
1. Register with role "Student"
2. View all events on dashboard
3. Click "Register" on any event
4. See it appear in "My Registered Events"

### As Admin:
1. Register with role "Admin"
2. See statistics cards (users, events, registrations)
3. Click "Create Event" button
4. Fill form and create event
5. Edit or delete events

---

## 📁 Project Structure

```
src/
├── app/              # Pages (Next.js App Router)
├── components/       # Reusable components
├── context/          # Auth context
└── lib/             # API utilities
```

---

## 🔑 Key Files

### Authentication
- `src/context/AuthContext.tsx` - Auth state management
- `src/lib/api.ts` - Axios with interceptors

### Pages
- `src/app/page.tsx` - Landing page
- `src/app/login/page.tsx` - Login
- `src/app/register/page.tsx` - Register
- `src/app/student/dashboard/page.tsx` - Student dashboard
- `src/app/admin/dashboard/page.tsx` - Admin dashboard

### Components
- `src/components/Navbar.tsx` - Navigation
- `src/components/ProtectedRoute.tsx` - Route protection

---

## 🎨 Features

### Landing Page (/)
- Hero section
- Features showcase
- CTA buttons

### Authentication
- Login with email/password
- Register with name, email, password, role
- Auto-redirect based on role

### Student Dashboard
- Browse events
- Register for events
- View registered events
- Cancel registrations

### Admin Dashboard
- Statistics cards
- Create events
- Edit events
- Delete events

---

## 🔧 Common Commands

```bash
# Development
npm run dev

# Production build
npm run build

# Start production
npm start

# Lint code
npm run lint
```

---

## 🐛 Quick Troubleshooting

### Can't connect to backend?
```bash
# Check backend is running
curl http://localhost:5000/

# Verify .env.local
cat .env.local
```

### Port already in use?
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
```

### Module errors?
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## 🚀 Deploy to Vercel (2 minutes)

1. **Push to GitHub:**
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

2. **Deploy:**
   - Go to vercel.com
   - Import repository
   - Add environment variable: `NEXT_PUBLIC_API_URL`
   - Deploy

Done! ✅

---

## 📱 Test Users

Create these for testing:

**Admin:**
- Email: admin@test.com
- Password: admin123
- Role: admin

**Student:**
- Email: student@test.com
- Password: student123
- Role: student

---

## 🎉 You're Ready!

Frontend running at: http://localhost:3000

**Quick Links:**
- Landing: http://localhost:3000/
- Login: http://localhost:3000/login
- Register: http://localhost:3000/register

**Need help?** Check README.md for detailed documentation.

---

Happy coding! 🚀
