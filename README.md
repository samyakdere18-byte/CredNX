# CredNex – Security Deposit & FDR Management Portal

**A centralized digital platform for managing Security Deposits and Fixed Deposit Receipts (FDRs).**

CredNex is a web-based management portal designed to digitize and streamline the complete lifecycle of security deposits and Fixed Deposit Receipts (FDRs). It provides a centralized platform for institutions, bank officers, regulatory officers, and administrators to submit, verify, approve, track, and manage FDR records.

## Key Features

- **Role-Based Authentication:** Separate access for System Administrators, AICTE Officers, Bank Officers, and Institution Administrators.
- **Institution Management:** Manage technical institutions and their registration details.
- **FDR Management:** Submit, view, and track Fixed Deposit Receipt records.
- **Bank Verification:** Dedicated verification workflow for bank officers.
- **Approval Workflow:** Review, approve, or reject submitted FDRs.
- **Lifecycle Management:** Track FDR status throughout its lifecycle.
- **Dashboard & Analytics:** Centralized dashboard for monitoring records and activities.
- **Reports:** Generate and manage FDR-related reports.
- **Admin Management:** Manage users, notifications, and portal settings.
- **Document Management:** Support for uploading and managing relevant documents.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript |
| Build Tool | Vite |
| Routing | React Router |
| Icons | Lucide React |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT, Passlib, Bcrypt |
| Validation | Pydantic |
| Deployment | Vercel, Render |

## System Architecture

CredNex follows a frontend-backend architecture.

1. **Frontend:** React-based user interface for administrators, officers, and institutions.
2. **Backend:** FastAPI provides REST APIs for authentication, FDR management, verification, and reporting.
3. **Database:** PostgreSQL stores user, institution, FDR, verification, and lifecycle information.
4. **Authentication:** JWT-based authentication and role-based access control secure application operations.

## Project Structure

```text
CredNex/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── admin.py
│   │   │   ├── auth.py
│   │   │   ├── dashboard.py
│   │   │   ├── fdrs.py
│   │   │   ├── institutions.py
│   │   │   ├── lifecycle.py
│   │   │   └── verification.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── database.py
│   │   │   └── security.py
│   │   │
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── main.py
│   │
│   ├── requirements.txt
│   ├── seed.py
│   └── render.yaml
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── DEPLOYMENT_GUIDE.md
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.11+
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/samyakdere18-byte/CredNX.git
cd CredNX
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example` and configure your database connection and security settings.

Example:

```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/aicte_fdr

SECRET_KEY=your-secure-secret-key
ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=60
REFRESH_TOKEN_EXPIRE_DAYS=7

FRONTEND_URL=http://localhost:5173
APP_ENV=development
DEBUG=true
```

Start the backend server:

```bash
uvicorn app.main:app --reload
```

Backend runs at:

`http://localhost:8000`

API documentation:

`http://localhost:8000/api/docs`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend runs at:

`http://localhost:5173`

### 4. Build for Production

To create a production frontend build:

```bash
npm run build
```

## API Documentation

CredNex provides REST API endpoints for the following modules:

| Module | Purpose |
|---|---|
| Authentication | Login and user authentication |
| Institutions | Institution management |
| FDR Management | FDR submission and tracking |
| Verification | Bank verification workflow |
| Lifecycle | FDR lifecycle operations |
| Dashboard | Dashboard information |
| Reports | Report management |
| Administration | User and system management |
| Notifications | Notification management |
| Settings | Portal configuration |

Interactive API documentation is available at `/api/docs`.

## Deployment

CredNex supports the following deployment architecture:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** Render PostgreSQL

For detailed deployment instructions, refer to [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

## Project Objective

The primary objective of CredNex is to simplify and digitize security deposit and FDR management through a centralized platform. It aims to improve transparency, reduce manual processing, streamline verification, and provide better tracking of FDR records.

## Future Enhancements

- Automated document verification.
- Advanced analytics and reporting.
- Email and real-time notifications.
- Enhanced security and audit tracking.
- Integration with banking systems.

## Author

**Samyak Dere**

GitHub: [@samyakdere18-byte](https://github.com/samyakdere18-byte)

---

⭐ If you find this project useful, consider giving it a star!
