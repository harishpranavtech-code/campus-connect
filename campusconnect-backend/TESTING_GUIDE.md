# 🧪 Testing Guide

Complete guide to test all CampusConnect Lite API endpoints.

## 🎯 Testing Methods

You can test using:
1. **cURL** (command line)
2. **Postman** (recommended for beginners)
3. **Browser** (for GET requests only)

---

## 🚀 Setup for Testing

### Start Server

```bash
npm start
```

Server should be running at: `http://localhost:5000`

---

## 📝 Test Sequence

### Phase 1: Health Check

**Test Server is Running:**

```bash
curl http://localhost:5000/
```

**Expected Response:**
```json
{
  "success": true,
  "message": "CampusConnect Lite API is running",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

### Phase 2: Admin Setup

**1. Register Admin User:**

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@test.com",
    "password": "admin123",
    "role": "admin"
  }'
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "...",
      "name": "Admin User",
      "email": "admin@test.com",
      "role": "admin"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**⚠️ IMPORTANT: Copy the token from response!**

Set as environment variable:
```bash
export ADMIN_TOKEN="your_token_here"
```

**2. Test Admin Login:**

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@test.com",
    "password": "admin123"
  }'
```

**3. Get Current User:**

```bash
curl http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

### Phase 3: Student Setup

**1. Register Student User:**

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Student User",
    "email": "student@test.com",
    "password": "student123",
    "role": "student"
  }'
```

**⚠️ IMPORTANT: Copy the token!**

```bash
export STUDENT_TOKEN="student_token_here"
```

**2. Test Student Login:**

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "student@test.com",
    "password": "student123"
  }'
```

---

### Phase 4: Event Management (Admin Only)

**1. Create Event:**

```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{
    "title": "Tech Symposium 2024",
    "description": "Annual technology event featuring latest innovations",
    "date": "2024-03-15T09:00:00Z"
  }'
```

**⚠️ IMPORTANT: Copy the event ID from response!**

```bash
export EVENT_ID="event_id_here"
```

**2. Get All Events:**

```bash
curl http://localhost:5000/api/events \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**3. Get Single Event:**

```bash
curl http://localhost:5000/api/events/$EVENT_ID \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**4. Update Event:**

```bash
curl -X PUT http://localhost:5000/api/events/$EVENT_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{
    "title": "Tech Symposium 2024 - Updated",
    "description": "Updated description with more details",
    "date": "2024-03-20T10:00:00Z"
  }'
```

**5. Test Student Cannot Create Event:**

```bash
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $STUDENT_TOKEN" \
  -d '{
    "title": "This Should Fail",
    "date": "2024-03-15T09:00:00Z"
  }'
```

**Expected:** 403 Forbidden error

---

### Phase 5: Event Registration (Student)

**1. Student Registers for Event:**

```bash
curl -X POST http://localhost:5000/api/register/$EVENT_ID \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**2. Get My Registrations:**

```bash
curl http://localhost:5000/api/register/my-registrations \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**3. Try Duplicate Registration (Should Fail):**

```bash
curl -X POST http://localhost:5000/api/register/$EVENT_ID \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**Expected:** 400 error - "Already registered"

**4. Cancel Registration:**

```bash
curl -X DELETE http://localhost:5000/api/register/$EVENT_ID \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**5. Re-register:**

```bash
curl -X POST http://localhost:5000/api/register/$EVENT_ID \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**6. Test Admin Cannot Register:**

```bash
curl -X POST http://localhost:5000/api/register/$EVENT_ID \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**Expected:** 403 Forbidden error

---

### Phase 6: Admin Dashboard

**1. Get Dashboard Statistics:**

```bash
curl http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalUsers": 2,
      "totalEvents": 1,
      "totalRegistrations": 1
    },
    "users": {
      "total": 2,
      "students": 1,
      "admins": 1
    },
    "events": {
      "total": 1,
      "upcoming": 1,
      "past": 0
    },
    "registrations": {
      "total": 1,
      "lastSevenDays": 1
    },
    "popularEvents": [...]
  }
}
```

**2. Get All Registrations:**

```bash
curl http://localhost:5000/api/admin/registrations \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**3. Get Event-Specific Registrations:**

```bash
curl http://localhost:5000/api/admin/registrations/$EVENT_ID \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**4. Test Student Cannot Access Admin Stats:**

```bash
curl http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer $STUDENT_TOKEN"
```

**Expected:** 403 Forbidden error

---

### Phase 7: Delete Operations

**1. Delete Event (Admin):**

```bash
curl -X DELETE http://localhost:5000/api/events/$EVENT_ID \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**2. Verify Event Deleted:**

```bash
curl http://localhost:5000/api/events \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

## 🔐 Security Tests

### 1. Test Without Token

```bash
curl http://localhost:5000/api/events
```

**Expected:** 401 Unauthorized

### 2. Test Invalid Token

```bash
curl http://localhost:5000/api/events \
  -H "Authorization: Bearer invalid_token_here"
```

**Expected:** 401 Invalid token

### 3. Test Wrong Role

Student trying to create event (already tested above).

---

## 📊 Complete Test Script

Create `test-api.sh`:

```bash
#!/bin/bash

BASE_URL="http://localhost:5000"

echo "🧪 Starting API Tests..."
echo ""

# Health Check
echo "✅ Testing Health Check..."
curl -s $BASE_URL/ | jq
echo ""

# Register Admin
echo "✅ Registering Admin..."
ADMIN_RESPONSE=$(curl -s -X POST $BASE_URL/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@test.com","password":"admin123","role":"admin"}')
ADMIN_TOKEN=$(echo $ADMIN_RESPONSE | jq -r '.data.token')
echo "Admin Token: $ADMIN_TOKEN"
echo ""

# Register Student
echo "✅ Registering Student..."
STUDENT_RESPONSE=$(curl -s -X POST $BASE_URL/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Student","email":"student@test.com","password":"student123"}')
STUDENT_TOKEN=$(echo $STUDENT_RESPONSE | jq -r '.data.token')
echo "Student Token: $STUDENT_TOKEN"
echo ""

# Create Event
echo "✅ Creating Event..."
EVENT_RESPONSE=$(curl -s -X POST $BASE_URL/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{"title":"Test Event","description":"Testing","date":"2024-03-15T09:00:00Z"}')
EVENT_ID=$(echo $EVENT_RESPONSE | jq -r '.data._id')
echo "Event ID: $EVENT_ID"
echo ""

# Register for Event
echo "✅ Student Registering for Event..."
curl -s -X POST $BASE_URL/api/register/$EVENT_ID \
  -H "Authorization: Bearer $STUDENT_TOKEN" | jq
echo ""

# Get Stats
echo "✅ Getting Admin Stats..."
curl -s $BASE_URL/api/admin/stats \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq
echo ""

echo "✅ All tests completed!"
```

Make it executable:
```bash
chmod +x test-api.sh
./test-api.sh
```

**Note:** Requires `jq` for JSON formatting. Install with:
```bash
# Mac
brew install jq

# Ubuntu/Debian
sudo apt-get install jq
```

---

## 🎯 Expected Results Checklist

- ✅ Server health check returns success
- ✅ Admin registration successful
- ✅ Student registration successful
- ✅ Admin can create events
- ✅ Student cannot create events (403)
- ✅ Student can register for events
- ✅ Duplicate registration fails (400)
- ✅ Admin can view statistics
- ✅ Student cannot access admin routes (403)
- ✅ Events can be updated by admin
- ✅ Events can be deleted by admin
- ✅ Unauthenticated requests fail (401)

---

## 🐛 Common Issues

### 1. "Network Error"
- Server not running
- Wrong port
- Check if server is on localhost:5000

### 2. "401 Unauthorized"
- Token not provided
- Token expired (24 hours)
- Wrong token format

### 3. "403 Forbidden"
- Correct token but wrong role
- This is expected behavior for security

### 4. "400 Bad Request"
- Missing required fields
- Invalid data format
- Duplicate entry (email/registration)

---

## 📱 Testing with Postman

1. **Import Collection:**
   - Create new collection in Postman
   - Add requests for each endpoint

2. **Set Environment Variables:**
   - `base_url`: `http://localhost:5000`
   - `admin_token`: (save after login)
   - `student_token`: (save after login)
   - `event_id`: (save after creating event)

3. **Use Variables:**
   ```
   URL: {{base_url}}/api/events
   Header: Authorization: Bearer {{admin_token}}
   ```

---

## ✅ Test Report Template

```
CampusConnect Lite API - Test Report
Date: [DATE]
Tester: [NAME]

| Test Case | Status | Notes |
|-----------|--------|-------|
| Health Check | ✅ | Server responding |
| Admin Registration | ✅ | Token received |
| Student Registration | ✅ | Token received |
| Admin Login | ✅ | Valid token |
| Create Event (Admin) | ✅ | Event created |
| Create Event (Student) | ✅ | 403 as expected |
| Register for Event | ✅ | Registration successful |
| Get My Registrations | ✅ | Shows registered events |
| Admin Stats | ✅ | All counts correct |
| Delete Event | ✅ | Event removed |

Overall Status: PASS ✅
```

---

**Happy Testing! 🧪**
