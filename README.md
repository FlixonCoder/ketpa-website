# Ketpa — Full-Stack Pet Care & Veterinary Booking Platform

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Media_Storage-3448C5?logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?logo=vercel&logoColor=white)

> **Freelance Client Project:** Designed and engineered end-to-end as a freelance full-stack service for **[Ketpa.in](https://ketpa.in)** — Bengaluru's pet care platform connecting pet parents with verified veterinarians.

Ketpa is a full-stack veterinary discovery and appointment booking platform built for Bengaluru's pet community. It brings together a pet parent web portal, a dual-role Admin & Veterinarian management dashboard, and a RESTful Node.js/Express backend with automated email confirmations, OTP verification, and cloud media storage.

---

## Architecture Overview

This repository is structured as a three-application monorepo:

1. **`frontend/` — Pet Parent Web Application** (`React 19 + Vite + Tailwind CSS`)
   Public discovery portal and authenticated pet parent experience for browsing verified veterinarians, locating emergency vets, booking 30-minute clinic slots, and managing pet/user profiles.
2. **`Admin/` — Dual-Role Admin & Veterinarian Dashboard** (`React 19 + Vite + Tailwind CSS`)
   Role-separated operational portal supporting both **Platform Admins** (vet onboarding, availability control, platform analytics, appointment oversight) and **Veterinarians** (earnings dashboard, appointment completion/cancellation, profile & fee management).
3. **`backend/` — REST API Server** (`Node.js ESM + Express 5 + MongoDB/Mongoose`)
   Handles JWT-based authentication for users, doctors, and admins, email OTP verification, slot conflict validation, Cloudinary image uploads, and HTML transactional emails via Nodemailer.

---

## Key Features

### Pet Parent Portal (`frontend/`)
- **Smart Vet Discovery (`/find-vets`)**:
  - Full-text, relevance-scored search across veterinarian name, clinic name, speciality, degree, and address.
  - Multi-select speciality filtering with URL-synced query parameters (`?q=`, `?spc=`, `?sort=`) and a responsive mobile filter drawer.
  - Sorting by relevance, consultation fees (low-to-high / high-to-low), experience, and alphabetical order.
  - Decimal star ratings (`0–5`), INR (`₹`) consultation fee badges, and live availability status.
- **Emergency Veterinary Care (`/emergency`)**:
  - Dedicated emergency vet listing filtered for emergency/critical care specialists, paired with a global floating **Emergency** action button for rapid access.
- **7-Day Appointment Scheduler (`/appointment/:docId`)**:
  - Dynamic 7-day calendar generating 30-minute slots between **10:00 AM and 9:00 PM**.
  - Real-time slot conflict checks against booked appointments.
  - Guardrails enforcing email verification, valid phone numbers, and a maximum of **2 active pending appointments** per user.
  - Self-service appointment cancellation (`/my-appointments`) that automatically releases the booked slot back to the veterinarian's schedule.
- **Authentication & Email OTP Verification (`/login`)**:
  - Registration and login with Indian phone number formatting (`+91 XXXXX XXXXX`), strong password validation, pet species capture, and JWT session persistence.
  - 6-digit email OTP verification with a **10-minute expiry** and a **30-second resend cooldown**.
- **Automated Confirmation Emails**:
  - Branded HTML confirmation emails sent to both the pet parent and the veterinarian upon booking, featuring one-click **Add to Google Calendar** (IST timezone) and **View on Google Maps** actions.
- **User & Pet Profile Management (`/my-profile`)**:
  - Editable personal and pet details (`pet`, `aboutPet`, address, DOB, gender) with a profile completion indicator, Cloudinary avatar uploads, and inline email verification.
- **Service Roadmap Showcase**:
  - Landing page highlights Vet Services alongside upcoming ecosystem verticals (**Pet Insurance**, **Grooming Products**, and **Adoption Alerts**).

### Admin Dashboard (`Admin/` — Admin Role)
- **Admin JWT Authentication**: Dedicated credential-based admin login (`aToken`).
- **Platform Analytics (`/admin-dashboard`)**: Overview of total registered doctors, total appointments, registered pet parents, and recent bookings.
- **Veterinarian Onboarding (`/add-doctor`)**: Full clinic onboarding form with Cloudinary profile photo upload, clinic name, certification ID, speciality, degree, experience, rating, consultation fees (`₹`), clinic address, and Google Maps link.
- **Directory & Appointment Control (`/doctor-list`, `/all-appointments`)**: Instant availability toggling per veterinarian and platform-wide appointment monitoring and cancellation.

### Veterinarian Portal (`Admin/` — Doctor Role)
- **Veterinarian JWT Authentication**: Dedicated doctor login (`dToken`).
- **Practice Dashboard (`/doctor-dashboard`)**: Real-time summary of earnings, total appointments, unique patients, and latest bookings.
- **Appointment Workflow (`/doctor-appointments`)**: Mark scheduled appointments as completed or cancelled.
- **Self-Service Profile (`/doctor-profile`)**: Update consultation fees, clinic address, and live availability status.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Pet Parent Frontend** | React 19, Vite 7, Tailwind CSS 3.4, React Router DOM 7, Axios, Framer Motion, Lucide React, React Icons, React Toastify |
| **Admin & Vet Portal** | React 19, Vite 7, Tailwind CSS 3.4, React Router DOM 7, Axios, Lucide React, React Toastify |
| **Backend API** | Node.js (ES Modules), Express 5, JSON Web Tokens (`jsonwebtoken`), `bcrypt`, `validator`, CORS, Dotenv |
| **Database & Storage** | MongoDB with Mongoose 8 (`ketpa` database), Cloudinary (`cloudinary` + `multer`) |
| **Transactional Email** | Nodemailer (HTML OTP & appointment confirmation emails with Google Calendar/Maps links) |
| **Deployment** | Vercel (`vercel.json` configured for `frontend`, `Admin`, and `backend`) |

---

## Project Structure

```text
ketpa/
├── Admin/                        # Dual-role Admin & Veterinarian Dashboard
│   ├── public/
│   ├── src/
│   │   ├── assets/               # Admin icons & brand assets
│   │   ├── components/           # Navbar, Sidebar
│   │   ├── context/              # AdminContext, DoctorContext, AppContext
│   │   ├── pages/
│   │   │   ├── Admin/            # Dashboard, AddDoctor, DoctorsList, Appointments
│   │   │   ├── Doctor/           # DoctorDashboard, DoctorAppointment, DoctorProfile
│   │   │   └── Login.jsx
│   │   └── App.jsx
│   ├── package.json
│   └── vercel.json
│
├── backend/                      # Express 5 REST API Server
│   ├── config/
│   │   ├── cloudinary.js         # Cloudinary SDK configuration
│   │   └── mongodb.js            # Mongoose connection to /ketpa
│   ├── controllers/
│   │   ├── adminController.js    # Admin auth, vet onboarding, dashboard, cancellations
│   │   ├── doctorController.js   # Vet auth, appointments, earnings, availability
│   │   ├── mailer.js             # Nodemailer OTP & booking confirmation templates
│   │   └── userController.js     # User auth, OTP verification, profile, bookings
│   ├── middlewares/
│   │   ├── authAdmin.js          # Admin JWT verification (atoken header)
│   │   ├── authDoctor.js         # Doctor JWT verification (dtoken header)
│   │   ├── authUser.js           # User JWT verification (token header)
│   │   └── multer.js             # Multipart upload handling
│   ├── models/
│   │   ├── appointmentModel.js
│   │   ├── doctorModel.js
│   │   └── userModel.js
│   ├── routes/
│   │   ├── adminRoute.js
│   │   ├── doctorRoute.js
│   │   └── userRoutes.js
│   ├── server.js
│   ├── package.json
│   └── vercel.json
│
├── frontend/                     # Pet Parent Web Application
│   ├── public/
│   ├── src/
│   │   ├── assets/               # UI illustrations, icons, brand assets
│   │   ├── Components/           # Navbar, Header, FindVetsNearYou, OurServices, Emergency, Footer, etc.
│   │   ├── Context/              # AppContext (doctors list, auth token, user profile)
│   │   ├── Pages/                # Home, FindVets, EmergencyVets, Appointments, MyAppointements, MyProfile, Login, About, Contact
│   │   └── App.jsx
│   ├── package.json
│   └── vercel.json
│
├── .gitignore
└── README.md
```

---

## API Endpoints Reference

### User Routes (`/api/user`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/user/register` | Public | Register pet parent account & dispatch 6-digit email OTP |
| `POST` | `/api/user/login` | Public | Authenticate user and issue JWT token |
| `POST` | `/api/user/verify-otp` | Public | Verify 6-digit email OTP and issue JWT token |
| `POST` | `/api/user/resend-otp` | Public | Regenerate and resend verification OTP |
| `GET` | `/api/user/get-profile` | `token` | Fetch authenticated user & pet profile |
| `POST` | `/api/user/update-profile` | `token` | Update profile details and optional avatar image (`multipart/form-data`) |
| `POST` | `/api/user/book-appointment` | `token` | Book a vet slot and send confirmation emails |
| `GET` | `/api/user/appointments` | `token` | List all appointments for the authenticated user |
| `POST` | `/api/user/cancel-appointment` | `token` | Cancel an appointment and free the booked slot |

### Doctor Routes (`/api/doctor`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/doctor/list` | Public | Fetch public veterinarian directory (excludes password & email) |
| `POST` | `/api/doctor/login` | Public | Authenticate veterinarian and issue JWT token |
| `GET` | `/api/doctor/appointments` | `dtoken` | Fetch appointments assigned to the logged-in vet |
| `POST` | `/api/doctor/complete-appointment` | `dtoken` | Mark an appointment as completed |
| `POST` | `/api/doctor/cancel-appointment` | `dtoken` | Cancel an assigned appointment |
| `GET` | `/api/doctor/dashboard` | `dtoken` | Fetch vet earnings, patient count, and recent appointments |
| `GET` | `/api/doctor/profile` | `dtoken` | Fetch logged-in veterinarian profile |
| `POST` | `/api/doctor/update-profile` | `dtoken` | Update consultation fees, address, and availability |

### Admin Routes (`/api/admin`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/admin/login` | Public | Authenticate platform admin and issue JWT token |
| `POST` | `/api/admin/add-doctor` | `atoken` | Onboard a new veterinarian with Cloudinary image upload (`multipart/form-data`) |
| `POST` | `/api/admin/all-doctors` | `atoken` | Retrieve full veterinarian directory |
| `POST` | `/api/admin/change-availability` | `atoken` | Toggle a veterinarian's availability status |
| `GET` | `/api/admin/appointments` | `atoken` | Retrieve all platform appointments |
| `POST` | `/api/admin/cancel-appointment` | `atoken` | Cancel any appointment and release the doctor's slot |
| `GET` | `/api/admin/dashboard` | `atoken` | Fetch total doctors, users, appointments, and latest bookings |

---

## Environment Variables

Create `.env` files inside `backend/`, `frontend/`, and `Admin/` before running locally.

### `backend/.env`

```env
PORT=4000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>
JWT_SECRET=your_jwt_secret_key

ADMIN_EMAIL=admin@ketpa.in
ADMIN_PASSWORD=your_secure_admin_password

CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

# Gmail account & App Password used by Nodemailer
USER=your_gmail_address@gmail.com
PASSWORD=your_gmail_app_password
```

### `frontend/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
```

### `Admin/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
```

---

## Getting Started (Local Development)

### Prerequisites
- **Node.js** `v18+` and **npm**
- **MongoDB** (MongoDB Atlas cluster or local instance)
- **Cloudinary** account (for user & doctor image uploads)
- **Gmail** account with an App Password (for OTP and booking confirmation emails)

### 1. Clone the Repository

```bash
git clone https://github.com/FlixonCoder/ketpa-website.git
cd ketpa-website
```

### 2. Start the Backend API

```bash
cd backend
npm install
npm run server
```
> Use `npm start` for production (`node server.js`) or `npm run server` for development with `nodemon`.

### 3. Start the Pet Parent Frontend

```bash
cd frontend
npm install
npm run dev
```

### 4. Start the Admin & Veterinarian Panel

```bash
cd Admin
npm install
npm run dev
```

---

## Deployment

Each application (`frontend/`, `Admin/`, and `backend/`) includes its own `vercel.json` configuration:
- **`backend/vercel.json`** routes all incoming requests to `server.js` using `@vercel/node`.
- **`frontend/vercel.json`** and **`Admin/vercel.json`** configure SPA fallback rewrites (`/(.*) -> /`) for client-side React Router navigation.

---

## Freelance Engagement & Author

This platform was designed and built as a freelance client engagement for **[Ketpa.in](https://ketpa.in)**.

- **Developer:** Mohammed Saqib Junaid Khan ([`@FlixonCoder`](https://github.com/FlixonCoder))
