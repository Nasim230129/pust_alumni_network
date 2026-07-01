# PUST Alumni Management System

A production-ready, secure, and modern full-stack web application designed for **Pabna University of Science and Technology (PUST)**. The system bridges communication gaps between graduates (alumni), current students, department administrators, and employers.

---

## 🚀 Tech Stack

### Frontend (`/client`)
- **Core**: React.js 19, Vite, React Router DOM v6
- **Styling**: Tailwind CSS (Vanilla utilities)
- **State & Data**: Axios, React Hook Form, TanStack React Query (v5)
- **Charts & Motion**: Recharts, Framer Motion, Chart.js
- **Notifiers**: React Hot Toast, SweetAlert2, React Icons

### Backend (`/server`)
- **Core**: Node.js, Express.js (ES Module syntax)
- **Database**: MongoDB Atlas / Local MongoDB via Mongoose ODM
- **Real-Time features**: Socket.io (real-time chat, online statuses, typing notifications)
- **Security**: JWT (Access and Refresh Token rotation), Cookie Parser, bcryptjs, Helmet, CORS, Express Rate Limit
- **Mailers & Utils**: Nodemailer (OTP, ticket dispatchers), Multer (file handling)

---

## 📂 Project Structure

```bash
/pust_alumni
  ├── /client                 # React 19 + Vite Frontend
  │     ├── /src
  │     │    ├── /api         # Axios configurations & Interceptors
  │     │    ├── /components  # Reusable UI widgets (Navbar, Sidebar, Footer)
  │     │    ├── /context     # Global AuthContext & Socket.io contexts
  │     │    ├── /hooks       # Theme hooks (useDarkMode, useAuth)
  │     │    ├── /layouts     # Layout templates (PublicLayout, DashboardLayout)
  │     │    ├── /pages       # Landing, directories, portals, and dashboards
  │     │    └── index.css    # Global CSS styles (Glassmorphism definitions)
  │     └── tailwind.config.js
  │
  └── /server                 # Express.js Backend
        ├── /config           # Mongoose DB connector
        ├── /controllers      # Controllers (Auth, Profile, Jobs, Events, Admin)
        ├── /middlewares      # JWT verifies, Multer uploaders, global error catches
        ├── /models           # MongoDB collection schemas (User, Profile, etc.)
        ├── /routes           # API routes mappings
        ├── /services         # Nodemailer SMTP email transmitters
        ├── /uploads          # Local cache directory for temporary uploads
        ├── seed.js           # Mock Database initialization script
        └── server.js         # Entry point (Express + Socket.io Server)
```

---

## 🛠️ Getting Started & Run Locally

### 1. Prerequisite
Ensure you have **Node.js** and **MongoDB** installed and running on your system.

### 2. Backend Setup
1. Open a terminal and navigate to the `/server` directory:
   ```bash
   cd server
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Copy `.env` and configure your SMTP settings for email verification (optional in development):
   - `SMTP_HOST`
   - `SMTP_PORT`
   - `SMTP_USER`
   - `SMTP_PASS`
   - `SMTP_FROM`

   If SMTP variables are not configured, the app will still work locally and print OTP / reset details to the terminal.
4. Initialize/Seed the database (Inserts academic departments and mock accounts):
   ```bash
   node seed.js
   ```
5. Start the backend development server:
   ```bash
   npm run start
   ```
   *The server will start listening on http://localhost:5000.*

### 3. Frontend Setup
1. Open another terminal and navigate to the `/client` directory:
   ```bash
   cd client
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Start the Vite hot-reloading development server:
   ```bash
   npm run dev
   ```
   *The client will start running on http://localhost:5173.*

---

## 🔑 Mock Credentials for Quick Testing

You can use the following mock profiles (pre-configured during the database seed command) to verify dashboard features:

| Role | Email | Password | Features |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `admin@pust.ac.bd` | `password123` | Analytics graphs, user approvals, department CRUD, notices editor |
| **Alumni** | `alumni@pust.ac.bd` | `password123` | Bio edits, donations, student mentoring, job portals |
| **Student** | `student@pust.ac.bd` | `password123` | CV application status tracker, alumni directory guidance, live chat |
| **Employer** | `employer@pust.ac.bd` | `password123` | Vacancy publishing form, candidate profile reviewer, hire status toggles |
