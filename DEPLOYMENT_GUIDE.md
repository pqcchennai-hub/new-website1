# QMS Application - Deployment Guide

## 🚀 Quick Deployment (Free Hosting)

We'll deploy using:
- **Frontend**: Vercel (free tier)
- **Backend**: Render.com (free tier)
- **Database**: MongoDB Atlas (free tier)

Total Cost: **$0/month** ✨

---

## Step 1: Setup MongoDB Atlas (Database)

### 1.1 Create Account
1. Go to https://www.mongodb.com/cloud/atlas/register
2. Sign up with Google/Email
3. Choose **FREE** M0 tier
4. Select a cloud provider (AWS recommended)
5. Choose region closest to you

### 1.2 Create Database
1. Click "Build a Database"
2. Choose **M0 FREE** tier
3. Click "Create"
4. Wait for cluster creation (~3 minutes)

### 1.3 Create Database User
1. Click "Database Access" in left menu
2. Click "Add New Database User"
3. Username: `qmsadmin`
4. Password: Generate secure password (save it!)
5. Database User Privileges: "Read and write to any database"
6. Click "Add User"

### 1.4 Whitelist IP Address
1. Click "Network Access" in left menu
2. Click "Add IP Address"
3. Click "Allow Access from Anywhere" (0.0.0.0/0)
4. Click "Confirm"

### 1.5 Get Connection String
1. Click "Database" in left menu
2. Click "Connect" on your cluster
3. Choose "Connect your application"
4. Copy the connection string
5. Replace `<password>` with your database password
6. Replace `<dbname>` with `qms-db`

Example:
```
mongodb+srv://qmsadmin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/qms-db?retryWrites=true&w=majority
```

**Save this connection string!** You'll need it for backend deployment.

---

## Step 2: Deploy Backend (Render.com)

### 2.1 Prepare Backend
1. Create `server/package.json` start script (already done)
2. Ensure all dependencies are in package.json

### 2.2 Create Render Account
1. Go to https://render.com/
2. Sign up with GitHub
3. Authorize Render to access your repositories

### 2.3 Create Web Service
1. Click "New +" → "Web Service"
2. Connect your GitHub repository OR use "Public Git repository"
3. If using public repo, enter: `https://github.com/YOUR_USERNAME/qms-app` (you'll need to push to GitHub first)

### 2.4 Configure Service
- **Name**: `qms-backend`
- **Region**: Choose closest to you
- **Branch**: `main`
- **Root Directory**: `server`
- **Runtime**: `Node`
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Instance Type**: `Free`

### 2.5 Add Environment Variables
Click "Advanced" → "Add Environment Variable":

```
NODE_ENV=production
PORT=10000
MONGODB_URI=mongodb+srv://qmsadmin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/qms-db?retryWrites=true&w=majority
JWT_SECRET=your-super-secret-production-key-change-this-to-random-string
CLIENT_URL=https://YOUR_FRONTEND_URL.vercel.app
MAX_FILE_SIZE_MB=10
```

**Note**: You'll update `CLIENT_URL` after deploying frontend.

### 2.6 Deploy
1. Click "Create Web Service"
2. Wait for deployment (~5 minutes)
3. Your backend URL will be: `https://qms-backend.onrender.com`

**Save this URL!**

---

## Step 3: Deploy Frontend (Vercel)

### 3.1 Update API URL
Edit `client/.env.production`:
```env
VITE_API_URL=https://qms-backend.onrender.com/api
```

Or create the file if it doesn't exist.

### 3.2 Install Vercel CLI
```bash
npm install -g vercel
```

### 3.3 Deploy Frontend
```bash
cd client
vercel login
vercel --prod
```

Follow the prompts:
- Set up and deploy? **Y**
- Which scope? Choose your account
- Link to existing project? **N**
- Project name? `qms-frontend`
- Directory? `./`
- Override settings? **N**

### 3.4 Get Frontend URL
After deployment, you'll get a URL like:
```
https://qms-frontend.vercel.app
```

**Save this URL!**

---

## Step 4: Update Backend CORS

### 4.1 Update Render Environment
1. Go to Render dashboard
2. Click on your `qms-backend` service
3. Go to "Environment"
4. Update `CLIENT_URL` to your Vercel URL:
   ```
   CLIENT_URL=https://qms-frontend.vercel.app
   ```
5. Click "Save Changes"
6. Service will auto-redeploy

---

## Step 5: Create First Admin User

### 5.1 Using PowerShell
```powershell
$body = @{
    name = "Admin User"
    email = "admin@qms.com"
    password = "Admin@123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://qms-backend.onrender.com/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body $body
```

### 5.2 Using curl
```bash
curl -X POST https://qms-backend.onrender.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@qms.com",
    "password": "Admin@123",
    "role": "admin"
  }'
```

---

## Step 6: Test Your Deployed Application

1. Open your frontend URL: `https://qms-frontend.vercel.app`
2. Login with:
   - Email: `admin@qms.com`
   - Password: `Admin@123`
3. Test all features!

---

## 🎉 Your Application is Live!

**Frontend URL**: https://qms-frontend.vercel.app
**Backend URL**: https://qms-backend.onrender.com

---

## Alternative: GitHub Pages + Render

If you prefer GitHub:

### Push to GitHub First
```bash
cd "c:/Users/QC/new website"
git init
git add .
git commit -m "Initial commit - QMS Application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/qms-app.git
git push -u origin main
```

Then follow Render deployment steps above, selecting your GitHub repository.

---

## Troubleshooting

### Backend not starting on Render
- Check "Logs" tab in Render dashboard
- Verify MongoDB connection string is correct
- Ensure all environment variables are set

### Frontend can't connect to backend
- Verify `VITE_API_URL` in client/.env.production
- Check CORS settings (CLIENT_URL in backend)
- Check browser console for errors

### Database connection failed
- Verify MongoDB Atlas IP whitelist includes 0.0.0.0/0
- Check database user credentials
- Ensure connection string format is correct

### File uploads not working
- Render free tier has ephemeral storage
- Consider using AWS S3 or Cloudinary for production file storage

---

## Production Considerations

### Security
- [ ] Change JWT_SECRET to a strong random string
- [ ] Use strong passwords for database users
- [ ] Enable MongoDB Atlas IP whitelisting (specific IPs)
- [ ] Add rate limiting
- [ ] Enable HTTPS only

### Performance
- [ ] Consider upgrading to paid tiers for better performance
- [ ] Add CDN for static assets
- [ ] Implement caching
- [ ] Optimize database queries

### Monitoring
- [ ] Set up error tracking (Sentry)
- [ ] Monitor uptime (UptimeRobot)
- [ ] Set up logging (LogRocket)

---

## Free Tier Limitations

### Render.com Free Tier
- ⚠️ Spins down after 15 minutes of inactivity
- ⚠️ Cold start takes ~30 seconds
- ✅ 750 hours/month free
- ✅ Automatic SSL

### Vercel Free Tier
- ✅ Unlimited deployments
- ✅ Automatic SSL
- ✅ Global CDN
- ⚠️ 100GB bandwidth/month

### MongoDB Atlas Free Tier
- ✅ 512MB storage
- ✅ Shared RAM
- ✅ Suitable for development/testing

---

## Upgrade Path

When ready for production:
- **Render**: $7/month for always-on instance
- **Vercel**: $20/month for Pro features
- **MongoDB Atlas**: $9/month for dedicated cluster

---

## 📞 Support

If deployment fails:
1. Check error logs in Render dashboard
2. Verify all environment variables
3. Test backend health: `https://qms-backend.onrender.com/api/health`
4. Check browser console for frontend errors

---

**Congratulations! Your QMS application is now live on the internet! 🚀**
