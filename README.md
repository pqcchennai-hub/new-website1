# QMS Web Application

A comprehensive Quality Management System built with the MERN stack (MongoDB, Express, React, Node.js).

## 🌟 Features

### ✅ Implemented Modules

#### 1. **Document Control**
- Upload and manage quality documents (SOPs, policies, procedures)
- Version control with change history
- Approval workflow with status tracking (Draft, Pending, Approved, Obsolete)
- File download functionality
- Role-based access control

#### 2. **Non-Conformance Reports (NCR)**
- Create and track quality non-conformances
- Severity levels: Minor, Major, Critical
- Type classification: Product, Process, System, Supplier
- Status tracking: Open, Closed
- Root cause analysis support (5 Whys, Fishbone)
- Advanced filtering

#### 3. **CAPA (Corrective & Preventive Actions)**
- Link corrective actions to NCRs
- Action plan tracking
- Due date management with overdue alerts
- Status progression: Open → Implemented → Verified → Closed
- Effectiveness verification
- Automatic verifier tracking

### 🔐 Authentication & Authorization

- JWT-based authentication
- Role-based access control (RBAC)
- **4 User Roles:**
  - **Admin**: Full system access
  - **Quality Manager**: Manage documents, NCRs, CAPAs
  - **Auditor**: View and audit capabilities
  - **Employee**: View access, can create NCRs

### 🎨 UI/UX Features

- Modern, premium design with Tailwind CSS
- Dark mode support
- Fully responsive (mobile, tablet, desktop)
- Color-coded status indicators
- Smooth animations and transitions
- Toast notifications for user feedback
- Form validation with error messages

## 🚀 Getting Started

### Prerequisites

- Node.js v16+ 
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
cd "c:/Users/QC/new website"
```

2. **Install server dependencies**
```bash
cd server
npm install
```

3. **Install client dependencies**
```bash
cd ../client
npm install
```

4. **Configure environment variables**

Create `server/.env`:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/qms-db
JWT_SECRET=qms-secret-key-2024-change-in-production
CLIENT_URL=http://localhost:5173
MAX_FILE_SIZE_MB=10
```

Create `client/.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

5. **Start MongoDB** (if using local installation)
```bash
net start MongoDB
```

6. **Start the application**

Terminal 1 - Server:
```bash
cd server
npm run dev
```

Terminal 2 - Client:
```bash
cd client
npm run dev
```

7. **Access the application**
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api

### First User Setup

The first user can self-register. Use PowerShell to create an admin:

```powershell
$body = @{
    name = "Admin User"
    email = "admin@qms.com"
    password = "Admin@123"
    role = "admin"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Headers @{"Content-Type"="application/json"} -Body $body
```

Then login at http://localhost:5173 with:
- Email: `admin@qms.com`
- Password: `Admin@123`

## 📁 Project Structure

```
new website/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── context/       # React Context (Auth)
│   │   ├── layouts/       # Layout components
│   │   ├── pages/         # Page components
│   │   ├── routes/        # Route configuration
│   │   ├── services/      # API services
│   │   └── utils/         # Utility functions
│   ├── public/
│   └── package.json
│
├── server/                # Node.js backend
│   ├── src/
│   │   ├── config/       # Configuration files
│   │   ├── controllers/  # Route controllers
│   │   ├── middleware/   # Express middleware
│   │   ├── models/       # Mongoose models
│   │   ├── routes/       # API routes
│   │   ├── utils/        # Utility functions
│   │   ├── validation/   # Joi validation schemas
│   │   ├── app.js        # Express app setup
│   │   └── server.js     # Server entry point
│   ├── uploads/          # File uploads directory
│   └── package.json
│
├── QUICK_START.md        # Quick setup guide
├── TESTING_GUIDE.md      # Comprehensive testing guide
└── README.md             # This file
```

## 🛠️ Technology Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router** - Routing
- **React Hook Form** - Form handling
- **Axios** - HTTP client
- **Heroicons** - Icons
- **Day.js** - Date formatting
- **React Hot Toast** - Notifications

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **Joi** - Validation
- **Multer** - File uploads
- **Bcrypt** - Password hashing
- **Helmet** - Security headers
- **Morgan** - Logging

## 📊 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register user | No (first user) / Admin |
| POST | `/api/auth/login` | Login | No |
| GET | `/api/auth/me` | Get profile | Yes |
| GET | `/api/auth/users` | List users | Admin |
| PATCH | `/api/auth/users/:id/role` | Update role | Admin |

### Document Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/documents` | List documents | Yes |
| POST | `/api/documents` | Create document | Admin/QM |
| GET | `/api/documents/:id` | Get document | Yes |
| PUT | `/api/documents/:id` | Update document | Admin/QM |
| DELETE | `/api/documents/:id` | Delete document | Admin |
| GET | `/api/documents/:id/download` | Download file | Yes |

### NCR Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/ncr` | List NCRs | Yes |
| POST | `/api/ncr` | Create NCR | Yes |
| GET | `/api/ncr/:id` | Get NCR | Yes |
| PUT | `/api/ncr/:id` | Update NCR | Admin/QM |
| DELETE | `/api/ncr/:id` | Delete NCR | Admin |

### CAPA Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/capa` | List CAPAs | Yes |
| POST | `/api/capa` | Create CAPA | Admin/QM |
| GET | `/api/capa/:id` | Get CAPA | Yes |
| PUT | `/api/capa/:id` | Update CAPA | Admin/QM |
| DELETE | `/api/capa/:id` | Delete CAPA | Admin |

## 🧪 Testing

See [TESTING_GUIDE.md](./TESTING_GUIDE.md) for comprehensive testing instructions.

Quick test checklist:
- [ ] User authentication works
- [ ] Document upload and download
- [ ] NCR creation with different severities
- [ ] CAPA creation linked to NCR
- [ ] Role-based permissions
- [ ] Dark mode toggle
- [ ] Mobile responsive design

## 🔜 Upcoming Features

### Phase 3 - Remaining Modules
- [ ] **Audit Management** - Plan and execute internal/external audits
- [ ] **Training Management** - Track employee training and competencies
- [ ] **Risk Management** - Risk assessment and mitigation
- [ ] **Dashboard & Analytics** - KPI visualization and reporting

### Phase 4 - Advanced Features
- [ ] Email notifications
- [ ] Automated reminders (cron jobs)
- [ ] Advanced reporting and exports
- [ ] Audit trail for all changes
- [ ] Mobile app (React Native)
- [ ] AI-powered root cause analysis

## 🐛 Known Issues

None currently. Please report any bugs you find!

## 📝 License

This project is proprietary software for quality management purposes.

## 👥 Support

For issues, questions, or feature requests, please contact the development team.

## 🙏 Acknowledgments

Built with modern web technologies and best practices for quality management systems.

---

**Version:** 1.0.0  
**Last Updated:** December 2025  
**Status:** Active Development
