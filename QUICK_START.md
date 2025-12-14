# QMS Application - Quick Start Guide

## 🚀 Quick Setup (5 Minutes)

### Step 1: Install Dependencies

Open **two** terminal windows in the project root:

**Terminal 1 - Server:**
```powershell
cd server
npm install
```

**Terminal 2 - Client:**
```powershell
cd client
npm install
```

### Step 2: Configure Environment

Create `server/.env` file with this content:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/qms-db
JWT_SECRET=qms-secret-key-2024-change-in-production
CLIENT_URL=http://localhost:5173
MAX_FILE_SIZE_MB=10
```

**Note:** If you don't have MongoDB installed locally, you can:
- Install MongoDB Community Edition from https://www.mongodb.com/try/download/community
- OR use MongoDB Atlas (free cloud): https://www.mongodb.com/cloud/atlas/register
  - Update `MONGODB_URI` with your Atlas connection string

### Step 3: Start MongoDB (if using local)

```powershell
# Start MongoDB service
net start MongoDB

# Or if installed via installer, it should auto-start
```

### Step 4: Start the Application

**Terminal 1 - Start Server:**
```powershell
cd server
npm run dev
```

You should see:
```
Server listening on port 5000
MongoDB connected successfully
```

**Terminal 2 - Start Client:**
```powershell
cd client
npm run dev
```

You should see:
```
VITE ready in XXX ms
Local: http://localhost:5173/
```

### Step 5: Create First Admin User

Open browser to http://localhost:5173

**IMPORTANT:** The first user registration is open (no auth required). After that, only admins can create users.

You'll see a login page. Since there are no users yet, we need to register the first one via API.

**Option A - Using PowerShell:**
```powershell
$headers = @{
    "Content-Type" = "application/json"
}

$body = @{
    name = "Admin User"
    email = "admin@qms.com"
    password = "Admin@123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Headers $headers -Body $body
```

**Option B - Using Postman/Insomnia:**
- Method: POST
- URL: `http://localhost:5000/api/auth/register`
- Headers: `Content-Type: application/json`
- Body (JSON):
```json
{
  "name": "Admin User",
  "email": "admin@qms.com",
  "password": "Admin@123",
  "role": "admin"
}
```

### Step 6: Login and Test

1. Go to http://localhost:5173
2. Login with:
   - **Email:** `admin@qms.com`
   - **Password:** `Admin@123`
3. You should see the Dashboard!

## ✅ What to Test First

### 1. Create a Document
- Click **Documents** in sidebar
- Click **New Document**
- Fill form and upload a PDF/Word file
- Submit and verify it appears in the list

### 2. Create an NCR
- Click **NCR** in sidebar
- Click **New NCR**
- Fill form with:
  - NCR Number: `NCR-2024-001`
  - Description: `Test non-conformance`
  - Type: `Product`
  - Severity: `Major`
- Submit and verify

### 3. Create a CAPA
- Click **CAPA** in sidebar
- Click **New CAPA**
- Select the NCR you just created
- Fill action plan and due date
- Submit and verify the NCR link works

### 4. Test Dark Mode
- Click the moon/sun icon in top bar
- Verify everything looks good in dark mode

## 🐛 Troubleshooting

### MongoDB Connection Failed
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Fix:** Start MongoDB service or update connection string

### Port 5000 Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Fix:** Kill the process or change PORT in .env

### Cannot Register User
```
Error: Authentication required
```
**Fix:** This means a user already exists. Login with existing credentials or reset the database

### File Upload Fails
**Fix:** Ensure `server/uploads` folder exists (it should be created automatically)

## 📝 Test Credentials

After setup, you can create these test users:

| Role | Email | Password | Permissions |
|------|-------|----------|-------------|
| Admin | admin@qms.com | Admin@123 | Full access |
| Quality Manager | qm@qms.com | QM@123 | Manage docs, NCR, CAPA |
| Employee | emp@qms.com | Emp@123 | View only, create NCR |

Create additional users via API (only admin can do this after first user):

```powershell
# Login as admin first to get token
$loginBody = @{
    email = "admin@qms.com"
    password = "Admin@123"
} | ConvertTo-Json

$loginResponse = Invoke-RestMethod -Uri "http://localhost:5000/api/auth/login" -Method POST -Headers @{"Content-Type"="application/json"} -Body $loginBody

$token = $loginResponse.token

# Create Quality Manager
$headers = @{
    "Content-Type" = "application/json"
    "Authorization" = "Bearer $token"
}

$qmBody = @{
    name = "Quality Manager"
    email = "qm@qms.com"
    password = "QM@123"
    role = "quality_manager"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Headers $headers -Body $qmBody
```

## 🎯 Next Steps

Once you've tested the basic functionality:
1. Report any bugs or issues
2. Suggest improvements
3. We can continue building:
   - Audit Management
   - Training Management
   - Risk Management
   - Dashboard with KPIs and charts
   - Email notifications
   - Advanced reporting

## 📞 Need Help?

Check the detailed `TESTING_GUIDE.md` for comprehensive testing instructions and troubleshooting.

Enjoy testing your QMS application! 🚀
