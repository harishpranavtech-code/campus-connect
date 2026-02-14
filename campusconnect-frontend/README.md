# CampusConnect Lite - Frontend

A modern, professional Next.js frontend for the CampusConnect Lite event management system.

## 🚀 Features

- **Next.js 14** with App Router
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **Dark Professional Theme**
- **JWT Authentication** stored in localStorage
- **Axios** with interceptors
- **Protected Routes** based on user roles
- **Responsive Design** - Mobile, tablet, and desktop
- **Role-Based Dashboards** - Separate for students and admins

## 📁 Project Structure

```
campusconnect-frontend/
├── src/
│   ├── app/
│   │   ├── layout.tsx           # Root layout with AuthProvider
│   │   ├── page.tsx             # Landing page
│   │   ├── globals.css          # Global styles with Tailwind
│   │   ├── login/
│   │   │   └── page.tsx         # Login page
│   │   ├── register/
│   │   │   └── page.tsx         # Registration page
│   │   ├── student/
│   │   │   └── dashboard/
│   │   │       └── page.tsx     # Student dashboard
│   │   └── admin/
│   │       └── dashboard/
│   │           └── page.tsx     # Admin dashboard
│   ├── components/
│   │   ├── Navbar.tsx           # Navigation bar
│   │   └── ProtectedRoute.tsx  # Route protection HOC
│   ├── context/
│   │   └── AuthContext.tsx     # Authentication context
│   └── lib/
│       └── api.ts              # Axios instance with interceptors
├── package.json
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── .env.example
```

## 🔧 Installation

### Prerequisites

- Node.js 18 or higher
- npm or yarn
- Backend API running (see backend README)

### Step 1: Clone or Extract

```bash
cd campusconnect-frontend
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Environment Setup

Create `.env.local` file in the root directory:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

**Important:** Update the URL to match your backend API URL.

### Step 4: Run Development Server

```bash
npm run dev
```

The application will start on `http://localhost:3000`

## 🎨 Pages Overview

### 1. Landing Page (`/`)
- Hero section with CTA buttons
- Features showcase
- Professional dark theme
- Accessible to everyone

### 2. Login Page (`/login`)
- Email and password fields
- Error handling
- Redirects to appropriate dashboard based on role

### 3. Register Page (`/register`)
- Full name, email, password fields
- Role selection (Student/Admin)
- Form validation
- Auto-login after registration

### 4. Student Dashboard (`/student/dashboard`)
- View all events
- Register for events
- View registered events
- Cancel registrations
- Real-time updates

### 5. Admin Dashboard (`/admin/dashboard`)
- Statistics cards (users, events, registrations)
- Create new events
- Edit existing events
- Delete events
- Modal-based event form

## 🔐 Authentication Flow

1. User logs in or registers
2. JWT token received from backend
3. Token stored in `localStorage`
4. Token attached to all API requests via Axios interceptor
5. User redirected to role-specific dashboard
6. Protected routes check authentication and role
7. Automatic logout on token expiration (401 response)

## 🛡️ Protected Routes

Routes are protected using the `ProtectedRoute` component:

- **Student Dashboard:** Requires `student` role
- **Admin Dashboard:** Requires `admin` role
- Automatic redirection if:
  - User not authenticated → `/login`
  - Wrong role → Appropriate dashboard

## 📱 Features by Role

### Student Features
- ✅ Browse all events
- ✅ Register for events (one-click)
- ✅ View registered events
- ✅ Cancel registrations
- ✅ See event details (date, description, organizer)

### Admin Features
- ✅ View dashboard statistics
- ✅ Create events (with modal form)
- ✅ Edit events
- ✅ Delete events
- ✅ Manage all events

## 🎨 UI Components

### Navbar
- Dynamic based on authentication state
- Shows login/register when not authenticated
- Shows user name, role badge, dashboard link, and logout when authenticated
- Sticky navigation

### Cards
- Event cards with hover effects
- Stat cards with gradients
- Responsive grid layouts

### Forms
- Clean input fields with icons
- Form validation
- Loading states
- Error messages

### Buttons
- Primary, secondary, and danger variants
- Loading states
- Icon support

## 🔌 API Integration

All API calls use the centralized Axios instance (`src/lib/api.ts`):

```typescript
import api from '@/lib/api';

// GET request
const response = await api.get('/events');

// POST request
const response = await api.post('/auth/login', { email, password });

// PUT request
const response = await api.put(`/events/${id}`, data);

// DELETE request
const response = await api.delete(`/events/${id}`);
```

### Axios Interceptors

**Request Interceptor:**
- Automatically attaches JWT token to all requests
- Reads token from `localStorage`

**Response Interceptor:**
- Handles 401 errors (expired tokens)
- Automatically logs out user
- Redirects to login page

## 🚀 Deployment on Vercel

### Prerequisites

- GitHub account
- Vercel account (sign up with GitHub)
- Backend deployed and accessible

### Step 1: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/campusconnect-frontend.git
git push -u origin main
```

### Step 2: Deploy on Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **"Import Project"**
3. Select your GitHub repository
4. Configure:
   - **Framework Preset:** Next.js
   - **Build Command:** `npm run build`
   - **Output Directory:** `.next`

### Step 3: Environment Variables

Add environment variable in Vercel:

- **Key:** `NEXT_PUBLIC_API_URL`
- **Value:** Your production backend URL (e.g., `https://your-backend.onrender.com/api`)

### Step 4: Deploy

Click **"Deploy"** and wait for deployment to complete.

Your app will be live at: `https://your-app.vercel.app`

### Step 5: Update Backend CORS

Update your backend's `FRONTEND_URL` environment variable to match your Vercel URL.

## 🔧 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend API URL | `http://localhost:5000/api` (dev)<br>`https://api.example.com/api` (prod) |

**Important:** 
- All environment variables must start with `NEXT_PUBLIC_` to be accessible in the browser
- Update `.env.local` for development
- Set in Vercel dashboard for production

## 📝 Scripts

```bash
# Development server
npm run dev

# Production build
npm run build

# Start production server
npm start

# Lint code
npm run lint
```

## 🎨 Customization

### Colors

Edit `tailwind.config.js` to change the color scheme:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        500: '#0ea5e9',  // Change this
        600: '#0284c7',  // And this
        // ...
      },
    },
  },
}
```

### Fonts

Update in `src/app/layout.tsx`:

```typescript
import { YourFont } from 'next/font/google';

const yourFont = YourFont({ subsets: ['latin'] });
```

## 🐛 Troubleshooting

### "Network Error" when making API requests

**Solution:**
1. Verify backend is running
2. Check `NEXT_PUBLIC_API_URL` in `.env.local`
3. Ensure CORS is configured in backend
4. Check browser console for errors

### Token expired or invalid

**Solution:**
- The app automatically logs out on token expiration
- Just log in again
- Backend tokens expire after 24 hours

### "Module not found" errors

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Styling not working

**Solution:**
```bash
# Rebuild Tailwind
npm run build
```

### Deployment fails on Vercel

**Solution:**
1. Check build logs in Vercel dashboard
2. Verify all dependencies in `package.json`
3. Ensure Node version is 18+
4. Check environment variables are set

## 🔒 Security Best Practices

1. **Environment Variables:**
   - Never commit `.env.local` to git
   - Use different values for dev/prod

2. **Token Storage:**
   - Tokens stored in localStorage
   - Automatically cleared on logout
   - Cleared on 401 errors

3. **HTTPS:**
   - Always use HTTPS in production
   - Vercel provides free SSL

4. **CORS:**
   - Backend should only allow your frontend domain

## 📚 Tech Stack Details

- **Next.js 14:** React framework with App Router
- **TypeScript:** Type safety and better DX
- **Tailwind CSS:** Utility-first CSS framework
- **Axios:** HTTP client with interceptors
- **Lucide React:** Beautiful icon library
- **React Context:** State management for auth

## 🎯 Key Features

✅ JWT Authentication with auto-refresh  
✅ Role-based routing (student/admin)  
✅ Protected routes  
✅ Axios interceptors  
✅ Responsive design  
✅ Dark professional theme  
✅ Real-time updates  
✅ Form validation  
✅ Error handling  
✅ Loading states  
✅ Toast notifications  
✅ Modal dialogs  
✅ SEO optimized  

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 License

ISC License - Free to use for learning and development.

---

**Built with ❤️ for CampusConnect Lite**
