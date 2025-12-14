# Deployment Checklist

## Before Deployment

- [ ] All dependencies installed (`npm install` in both client and server)
- [ ] Code tested locally
- [ ] Environment variables documented
- [ ] MongoDB Atlas account created
- [ ] Render.com account created
- [ ] Vercel account created (or CLI installed)

## MongoDB Atlas Setup

- [ ] Created free M0 cluster
- [ ] Created database user (username: qmsadmin)
- [ ] Saved database password
- [ ] Whitelisted IP (0.0.0.0/0)
- [ ] Copied connection string
- [ ] Replaced `<password>` in connection string
- [ ] Replaced database name with `qms-db`

## Backend Deployment (Render.com)

- [ ] Created new Web Service
- [ ] Set root directory to `server`
- [ ] Set build command: `npm install`
- [ ] Set start command: `npm start`
- [ ] Added environment variable: `NODE_ENV=production`
- [ ] Added environment variable: `MONGODB_URI=<connection_string>`
- [ ] Added environment variable: `JWT_SECRET=<random_string>`
- [ ] Added environment variable: `CLIENT_URL=*` (will update later)
- [ ] Added environment variable: `MAX_FILE_SIZE_MB=10`
- [ ] Deployment successful
- [ ] Copied backend URL
- [ ] Tested health endpoint: `/api/health`

## Frontend Deployment (Vercel)

- [ ] Updated `client/.env.production` with backend URL
- [ ] Installed Vercel CLI: `npm install -g vercel`
- [ ] Logged in: `vercel login`
- [ ] Deployed: `vercel --prod`
- [ ] Deployment successful
- [ ] Copied frontend URL
- [ ] Tested frontend loads

## Post-Deployment Configuration

- [ ] Updated `CLIENT_URL` in Render environment variables
- [ ] Backend redeployed with new CORS settings
- [ ] Created first admin user via API
- [ ] Tested login on deployed frontend
- [ ] Verified all features work:
  - [ ] Login/Logout
  - [ ] Documents module
  - [ ] NCR module
  - [ ] CAPA module
  - [ ] Dark mode
  - [ ] Mobile responsive

## URLs to Save

- **Frontend**: ___________________________________
- **Backend**: ___________________________________
- **MongoDB**: ___________________________________

## Credentials to Save

- **MongoDB User**: qmsadmin
- **MongoDB Password**: ___________________________________
- **Admin Email**: admin@qms.com
- **Admin Password**: ___________________________________

## Share with Team

- [ ] Shared frontend URL with team
- [ ] Created user accounts for team members
- [ ] Provided login instructions
- [ ] Documented any known issues

## Optional: GitHub Integration

- [ ] Initialized git repository
- [ ] Created GitHub repository
- [ ] Pushed code to GitHub
- [ ] Connected Render to GitHub (auto-deploy)
- [ ] Connected Vercel to GitHub (auto-deploy)

---

**Deployment Date**: _______________
**Deployed By**: _______________
**Status**: ☐ Success  ☐ Issues (see notes below)

**Notes**:
_______________________________________________
_______________________________________________
_______________________________________________
