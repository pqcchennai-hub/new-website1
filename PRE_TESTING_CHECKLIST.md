# ✅ QMS Application - Pre-Testing Checklist

Complete this checklist before starting your testing session.

## 📋 Environment Setup

### 1. MongoDB Setup
- [ ] MongoDB is installed OR
- [ ] MongoDB Atlas account created with connection string
- [ ] MongoDB service is running (if local)
- [ ] Can connect to MongoDB (test with `mongosh` command)

### 2. Node.js & npm
- [ ] Node.js v16+ installed (check: `node --version`)
- [ ] npm installed (check: `npm --version`)

### 3. Project Dependencies
- [ ] Server dependencies installed (`cd server && npm install`)
- [ ] Client dependencies installed (`cd client && npm install`)
- [ ] No installation errors reported

### 4. Environment Configuration
- [ ] Created `server/.env` file
- [ ] Set `MONGODB_URI` in server/.env
- [ ] Set `JWT_SECRET` in server/.env
- [ ] Created `client/.env` file (optional, has defaults)
- [ ] Set `VITE_API_URL` in client/.env (if needed)

### 5. File System
- [ ] `server/uploads` directory exists (created automatically on first upload)
- [ ] Write permissions verified for uploads directory

---

## 🚀 Server Startup

### Before Starting
- [ ] MongoDB is running
- [ ] Port 5000 is available (or changed in .env)
- [ ] No other process using port 5000

### Start Server
```bash
cd server
npm run dev
```

### Verify Server Started
- [ ] Console shows: "Server listening on port 5000"
- [ ] Console shows: "MongoDB connected successfully" (or similar)
- [ ] No error messages in console
- [ ] Can access: http://localhost:5000/api/health
- [ ] Health check returns: `{"status":"ok","timestamp":"..."}`

---

## 🎨 Client Startup

### Before Starting
- [ ] Server is running
- [ ] Port 5173 is available (default Vite port)

### Start Client
```bash
cd client
npm run dev
```

### Verify Client Started
- [ ] Console shows: "VITE ready in XXX ms"
- [ ] Console shows: "Local: http://localhost:5173/"
- [ ] No compilation errors
- [ ] Can access: http://localhost:5173
- [ ] Page loads without errors

---

## 👤 First User Creation

### Option A: Using PowerShell (Recommended)
```powershell
$body = @{
    name = "Admin User"
    email = "admin@qms.com"
    password = "Admin@123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body $body
```

### Option B: Using Postman/Insomnia
- [ ] Created POST request to `http://localhost:5000/api/auth/register`
- [ ] Set Content-Type header to `application/json`
- [ ] Added JSON body with name, email, password, role
- [ ] Sent request successfully
- [ ] Received 200/201 response with user data

### Verify User Created
- [ ] No error message received
- [ ] Response includes user object with email
- [ ] Can now login with these credentials

---

## 🔐 Login Test

### Login Steps
1. [ ] Navigate to http://localhost:5173
2. [ ] See login page (not error page)
3. [ ] Enter email: `admin@qms.com`
4. [ ] Enter password: `Admin@123`
5. [ ] Click login button
6. [ ] Redirected to dashboard
7. [ ] See user name in top bar
8. [ ] See sidebar navigation
9. [ ] No console errors in browser DevTools (F12)

---

## 🧪 Quick Functionality Test

### Dashboard
- [ ] Dashboard loads without errors
- [ ] User name displays correctly
- [ ] Role displays correctly
- [ ] Sidebar shows all menu items
- [ ] Dark mode toggle works

### Navigation
- [ ] Can click "Documents" in sidebar
- [ ] Can click "NCR" in sidebar
- [ ] Can click "CAPA" in sidebar
- [ ] Each page loads correctly
- [ ] "Coming Soon" pages show for incomplete modules

### Documents Module
- [ ] "New Document" button visible (admin/quality_manager only)
- [ ] Can click "New Document"
- [ ] Form loads with all fields
- [ ] Can select a file
- [ ] Required field validation works

### NCR Module
- [ ] "New NCR" button visible
- [ ] Can click "New NCR"
- [ ] Form loads with all fields
- [ ] Dropdowns populated correctly
- [ ] Required field validation works

### CAPA Module
- [ ] "New CAPA" button visible (admin/quality_manager only)
- [ ] Can click "New CAPA"
- [ ] Form loads with all fields
- [ ] NCR dropdown shows available NCRs
- [ ] Date picker works

---

## 🔍 Browser DevTools Check

### Console (F12 → Console)
- [ ] No red error messages
- [ ] No CORS errors
- [ ] No 404 errors
- [ ] No authentication errors

### Network (F12 → Network)
- [ ] API calls to localhost:5000 succeed
- [ ] Status codes are 200/201 (not 401/403/500)
- [ ] Response times are reasonable (< 1s)

### Application (F12 → Application → Local Storage)
- [ ] `qrms_token` exists after login
- [ ] `qrms_user` exists after login

---

## 📝 Test Data Preparation

### Sample Document
- [ ] Have a PDF or Word file ready (< 10MB)
- [ ] File is a valid document type

### Sample NCR Data
```
NCR Number: NCR-2024-001
Description: Sample non-conformance for testing
Type: Product
Severity: Major
```

### Sample CAPA Data
```
CAPA Number: CAPA-2024-001
Action Plan: Implement corrective measures
Due Date: [Future date]
```

---

## ✅ Ready to Test!

If all items above are checked, you're ready to proceed with comprehensive testing!

### Next Steps:
1. Follow **QUICK_START.md** for guided testing
2. Use **TESTING_GUIDE.md** for detailed test scenarios
3. Report any issues found

### Common Issues Reference

| Issue | Solution |
|-------|----------|
| MongoDB connection failed | Start MongoDB service or check connection string |
| Port already in use | Change port in .env or kill existing process |
| Cannot register user | User may already exist, try login instead |
| File upload fails | Check file size and type, verify uploads folder exists |
| CORS error | Verify CLIENT_URL in server .env matches client URL |
| Token expired | Logout and login again |

---

## 📞 Need Help?

If you're stuck on any step:
1. Check the error message carefully
2. Look in browser console (F12)
3. Check server terminal for errors
4. Refer to TESTING_GUIDE.md troubleshooting section
5. Verify all environment variables are set correctly

---

**Happy Testing! 🎉**

*Once you complete this checklist, you'll have a fully functional QMS application ready for comprehensive testing.*
