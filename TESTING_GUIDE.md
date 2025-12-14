# QMS Web Application - Testing Guide

## Prerequisites

Before testing, ensure you have:
- ✅ Node.js (v16 or higher)
- ✅ MongoDB (running locally or connection string ready)
- ✅ npm or yarn package manager

## Setup Instructions

### 1. Server Setup

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory with:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/qms-db
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
CLIENT_URL=http://localhost:5173
MAX_FILE_SIZE_MB=10
```

Start the server:
```bash
npm run dev
```

Server should start on: http://localhost:5000

### 2. Client Setup

```bash
cd client
npm install
```

Start the client:
```bash
npm run dev
```

Client should start on: http://localhost:5173

## Testing Workflow

### Step 1: Create Admin User (via API)

Since there's no registration UI yet, create an admin user via API:

**Using PowerShell:**
```powershell
$body = @{
    name = "Admin User"
    email = "admin@qms.com"
    password = "admin123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Body $body -ContentType "application/json"
```

**Or using curl (if available):**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@qms.com",
    "password": "admin123",
    "role": "admin"
  }'
```

### Step 2: Login to Application

1. Open browser: http://localhost:5173
2. Login with:
   - Email: `admin@qms.com`
   - Password: `admin123`

### Step 3: Test Document Module

1. Click **Documents** in sidebar
2. Click **New Document** button
3. Fill in form:
   - Title: "Quality Procedure SOP-001"
   - Document Number: "SOP-001"
   - Version: "1.0"
   - Status: "Draft"
   - Upload a PDF/DOC file
4. Click **Create Document**
5. Verify document appears in list
6. Test download functionality
7. Test edit functionality

### Step 4: Test NCR Module

1. Click **NCR** in sidebar
2. Click **New NCR** button
3. Fill in form:
   - NCR Number: "NCR-2024-001"
   - Description: "Product defect found in batch XYZ"
   - Type: "Product"
   - Severity: "Major"
4. Click **Create NCR**
5. Verify NCR appears in list with correct severity badge
6. Test filters (Status, Severity, Type)
7. Test edit functionality

### Step 5: Test CAPA Module

1. Click **CAPA** in sidebar
2. Click **New CAPA** button
3. Fill in form:
   - CAPA Number: "CAPA-2024-001"
   - Source NCR: Select the NCR created in Step 4
   - Action Plan: "Implement additional quality checks"
   - Due Date: Select a future date
4. Click **Create CAPA**
5. Verify CAPA appears in list
6. Click on NCR number to verify link works
7. Edit CAPA and change status to "Implemented"
8. Check "Effectiveness Verified" checkbox
9. Verify status updates

### Step 6: Test Role-Based Access

Create additional users with different roles:

**Quality Manager:**
```powershell
$body = @{
    name = "Quality Manager"
    email = "qm@qms.com"
    password = "qm123"
    role = "quality_manager"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Body $body -ContentType "application/json"
```

**Employee:**
```powershell
$body = @{
    name = "Employee User"
    email = "employee@qms.com"
    password = "emp123"
    role = "employee"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Body $body -ContentType "application/json"
```

Test permissions:
- Login as Employee → Should NOT see "New Document" button
- Login as Quality Manager → Should see "New Document" and "New NCR" buttons
- Login as Admin → Should see all management buttons

### Step 7: Test Dark Mode

1. Click the dark mode toggle in the top bar
2. Verify all pages render correctly in dark mode
3. Check color contrast and readability

### Step 8: Test Responsive Design

1. Open browser DevTools (F12)
2. Toggle device toolbar (Ctrl+Shift+M)
3. Test on mobile view (375px width)
4. Verify sidebar becomes hamburger menu
5. Test all forms on mobile

## API Endpoints to Test

### Authentication
- POST `/api/auth/register` - Register user
- POST `/api/auth/login` - Login
- GET `/api/auth/profile` - Get profile (requires auth)

### Documents
- GET `/api/documents` - List documents
- POST `/api/documents` - Create document (with file upload)
- GET `/api/documents/:id` - Get document
- PUT `/api/documents/:id` - Update document
- DELETE `/api/documents/:id` - Delete document
- GET `/api/documents/:id/download` - Download file

### NCR
- GET `/api/ncr` - List NCRs
- POST `/api/ncr` - Create NCR
- GET `/api/ncr/:id` - Get NCR
- PUT `/api/ncr/:id` - Update NCR
- DELETE `/api/ncr/:id` - Delete NCR

### CAPA
- GET `/api/capa` - List CAPAs
- POST `/api/capa` - Create CAPA
- GET `/api/capa/:id` - Get CAPA
- PUT `/api/capa/:id` - Update CAPA
- DELETE `/api/capa/:id` - Delete CAPA

## Common Issues & Solutions

### Issue: MongoDB Connection Error
**Solution:** Ensure MongoDB is running:
```bash
# Check if MongoDB is running
mongosh

# If not installed, install MongoDB Community Edition
# Or use MongoDB Atlas (cloud) and update MONGODB_URI
```

### Issue: Port Already in Use
**Solution:** Change port in `.env` file or kill process:
```powershell
# Find process using port 5000
netstat -ano | findstr :5000

# Kill process (replace PID)
taskkill /PID <PID> /F
```

### Issue: CORS Errors
**Solution:** Verify `CLIENT_URL` in server `.env` matches client URL

### Issue: File Upload Fails
**Solution:** 
- Check file size (max 10MB by default)
- Verify `uploads` folder exists in server directory
- Check file type is allowed (PDF, DOC, DOCX, XLS, XLSX, TXT)

### Issue: JWT Token Expired
**Solution:** Logout and login again

## Expected Behavior Checklist

- [ ] Can login successfully
- [ ] Dashboard shows user name and role
- [ ] Sidebar navigation works
- [ ] Can create documents with file upload
- [ ] Can download documents
- [ ] Can create NCRs with different severity levels
- [ ] Severity badges show correct colors
- [ ] Can create CAPAs linked to NCRs
- [ ] NCR link in CAPA list works
- [ ] Overdue CAPAs show in red
- [ ] Can filter NCRs and CAPAs
- [ ] Role-based permissions work correctly
- [ ] Dark mode toggles properly
- [ ] Mobile responsive design works
- [ ] Forms validate required fields
- [ ] Error messages display correctly
- [ ] Success toasts appear on actions

## Performance Testing

1. Create 50+ documents and verify pagination
2. Create 100+ NCRs and test filter performance
3. Upload large files (close to 10MB limit)
4. Test concurrent user sessions

## Next Steps After Testing

Once testing is complete, we can:
1. Fix any bugs found
2. Continue with remaining modules (Audit, Training, Risk)
3. Build the Dashboard with KPI widgets
4. Add email notifications
5. Implement advanced features (reports, analytics)

## Support

If you encounter any issues during testing, please note:
- Error message
- Steps to reproduce
- Browser console errors (F12 → Console tab)
- Network errors (F12 → Network tab)
