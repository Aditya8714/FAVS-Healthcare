# FAVS Healthcare – Hospital Management & Doctor Appointment System

A full-stack **MERN** (MongoDB, Express.js, React, Node.js) web application that replaces manual appointment booking with an online system for **patients**, **doctors** and **hospital admins**.

Built by **Team FAVS**: Aditya Kumar, Sahil and Vishakh Anant.

📑 **Project presentation:** [FAVS PPT.pdf](FAVS%20PPT.pdf)

---

## Problem

- Manual appointment booking and paper patient records are slow and error-prone.
- Patients can't see which doctors are available.
- There's no central place for appointment logs and patient history.
- Hospitals need secure, role-based access for admins, doctors and patients.

## Features

- **Patient portal** (`frontend/`): register, log in, browse departments and doctors, book appointments, and send messages to the hospital.
- **Admin dashboard** (`dashboard/`): view and manage all appointments (accept, reject, delete), add doctors with profile photos, add new admins, and read patient messages.
- **Role-based authentication:** passwords hashed with **bcrypt**; sessions use **JWT** tokens stored in HTTP-only cookies, with separate patient and admin access.
- **Doctor profiles:** doctor photos uploaded to **Cloudinary**.
- **REST API:** Express backend with structured controllers, routers, middleware and central error handling.
- **Responsive UI:** works on desktop and mobile.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend & dashboard | React 18, Vite, React Router, Axios, React Toastify |
| Backend | Node.js, Express.js, express-fileupload, cookie-parser, CORS |
| Database | MongoDB with Mongoose |
| Auth & security | bcrypt, JSON Web Tokens (JWT), validator |
| Media storage | Cloudinary |

## Project Structure

```
FAVS-Healthcare/
├── backend/      # Express REST API (controllers, models, routers, middlewares)
├── frontend/     # Patient-facing React app
├── dashboard/    # Admin React dashboard
└── FAVS_PPT.pdf  # Project presentation
```

## API Overview

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/v1/user/patient/register` | Public |
| POST | `/api/v1/user/login` | Public |
| GET | `/api/v1/user/doctors` | Public |
| POST | `/api/v1/user/doctor/addnew` | Admin |
| POST | `/api/v1/user/admin/addnew` | Admin |
| POST | `/api/v1/appointment/post` | Patient |
| GET | `/api/v1/appointment/getall` | Admin |
| PUT | `/api/v1/appointment/update/:id` | Admin |
| DELETE | `/api/v1/appointment/delete/:id` | Admin |
| POST | `/api/v1/message/send` | Public |
| GET | `/api/v1/message/getall` | Admin |

## Getting Started

### Prerequisites

- Node.js 18 or later
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account (free tier is enough), for doctor photos

### 1. Clone the repository

```bash
git clone https://github.com/Aditya8714/FAVS-Healthcare.git
cd FAVS-Healthcare
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a file `backend/config.env` (it is git-ignored, so your secrets stay private):

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
FRONTEND_URL_ONE=http://localhost:5173
FRONTEND_URL_TWO=http://localhost:5174
JWT_SECRET_KEY=your_long_random_secret
JWT_EXPIRES=7d
COOKIE_EXPIRE=7
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Start the API:

```bash
npm run dev     # runs on http://localhost:5000
```

### 3. Run the patient app

```bash
cd ../frontend
npm install
npm run dev     # usually http://localhost:5173
```

### 4. Run the admin dashboard

```bash
cd ../dashboard
npm install
npm run dev     # usually http://localhost:5174
```

## Possible Improvements

- Online payments for consultations
- Email/SMS appointment reminders
- Video consultations
- Doctor-side dashboard for managing their own schedules

## Team

**Team FAVS:** Aditya Kumar · Sahil · Vishakh Anant
