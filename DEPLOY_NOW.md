# 🚀 ONE-CLICK DEPLOYMENT GUIDE

## Fastest Way to Deploy (5 Minutes)

I'll help you deploy the QMS application to the internet for **FREE**!

---

## ⚡ Quick Deploy Steps

### Step 1: Setup Database (2 minutes)

1. **Go to MongoDB Atlas**: https://www.mongodb.com/cloud/atlas/register
2. **Sign up** (use Google for fastest signup)
3. **Create FREE cluster**:
   - Click "Build a Database"
   - Choose **M0 FREE**
   - Click "Create"
4. **Create user**:
   - Username: `qmsadmin`
   - Password: Click "Autogenerate Secure Password" and **COPY IT**
   - Click "Create User"
5. **Allow access**:
   - Click "Add IP Address"
   - Click "Allow Access from Anywhere"
   - Click "Confirm"
6. **Get connection string**:
   - Click "Connect" → "Connect your application"
   - **COPY** the connection string
   - Replace `<password>` with your password
   - Replace `myFirstDatabase` with `qms-db`

**Save this connection string!**

---

### Step 2: Deploy Backend (2 minutes)

#### Option A: Using Render.com (Recommended)

1. **Go to**: https://dashboard.render.com/
2. **Sign up** with GitHub
3. **Click**: "New +" → "Web Service"
4. **Select**: "Public Git repository" (if you haven't pushed to GitHub)
   - OR connect your GitHub repo if you have one
5. **Configure**:
   - Name: `qms-backend`
   - Root Directory: `server`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: **Free**
6. **Add Environment Variables** (click "Advanced"):
   ```
   NODE_ENV=production
   MONGODB_URI=<YOUR_MONGODB_CONNECTION_STRING>
   JWT_SECRET=qms-production-secret-2024-change-this
   CLIENT_URL=*
   MAX_FILE_SIZE_MB=10
   ```
7. **Click**: "Create Web Service"
8. **Wait** ~3 minutes for deployment
9. **Copy** your backend URL: `https://qms-backend-xxxx.onrender.com`

---

### Step 3: Deploy Frontend (1 minute)

#### Using Vercel (Easiest)

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Update API URL**:
   Edit `client/.env.production` (already created):
   ```
   VITE_API_URL=https://YOUR_BACKEND_URL.onrender.com/api
   ```
   Replace with your actual backend URL from Step 2.

3. **Deploy**:
   ```bash
   cd client
   vercel login
   vercel --prod
   ```

4. **Follow prompts**:
   - Set up and deploy? **Y**
   - Project name? `qms-app`
   - Override settings? **N**

5. **Get your URL**: `https://qms-app-xxxx.vercel.app`

---

### Step 4: Update Backend CORS

1. Go back to Render dashboard
2. Click your `qms-backend` service
3. Go to "Environment"
4. Update `CLIENT_URL` to your Vercel URL
5. Click "Save Changes"

---

### Step 5: Create Admin User

**PowerShell**:
```powershell
$body = @{
    name = "Admin"
    email = "admin@qms.com"
    password = "Admin@123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://YOUR_BACKEND_URL.onrender.com/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body $body
```

Replace `YOUR_BACKEND_URL` with your actual backend URL.

---

## ✅ Done! Your App is Live!

**Your Application URL**: `https://qms-app-xxxx.vercel.app`

**Login with**:
- Email: `admin@qms.com`
- Password: `Admin@123`

---

## 🎯 Alternative: Deploy to GitHub First

If you want version control:

```bash
# Initialize git
git init
git add .
git commit -m "QMS Application v1.0"

# Create repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/qms-app.git
git push -u origin main
```

Then use Render's GitHub integration for automatic deployments.

---

## ⚠️ Important Notes

### Free Tier Limitations:
- **Render**: Backend sleeps after 15 min of inactivity (30s cold start)
- **Vercel**: 100GB bandwidth/month
- **MongoDB**: 512MB storage

### For Production:
- Change `JWT_SECRET` to a random string
- Use strong admin password
- Consider upgrading to paid tiers for better performance

---

## 🐛 Troubleshooting

### Backend won't start?
- Check Render logs
- Verify MongoDB connection string
- Ensure all environment variables are set

### Frontend can't connect?
- Check `VITE_API_URL` in `.env.production`
- Verify backend is running (visit `/api/health`)
- Check browser console for errors

### Can't create admin user?
- Ensure backend is fully deployed
- Check backend URL is correct
- Try using Postman instead of PowerShell

---

## 📞 Need Help?

Check the detailed **DEPLOYMENT_GUIDE.md** for comprehensive instructions.

---

**Congratulations! Your QMS application is now live on the internet! 🎉**

Share your URL with your team and start managing quality processes!
