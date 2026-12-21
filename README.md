# Unified Transportation Booking Platform (MERN + React Native)

Full-stack transportation management and booking platform covering **Bus Booking**, **EV-Sewa**, and **Car Booking** across a shared Express/MongoDB backend, two React web dashboards, and two Expo React Native mobile apps.

---

## Architecture

```mermaid
flowchart TB
  API["Backend REST API\n(Node.js, Express, MongoDB, Razorpay)"]
  ADMIN["Admin Panel\n(React + Vite)"] --> API
  DRIVER_WEB["Driver Web Panel\n(React + Vite)"] --> API
  CUST_APP["Customer Mobile App\n(React Native + Expo)"] --> API
  DRV_APP["Driver Mobile App\n(React Native + Expo)"] --> API
```

---

## Repository Structure

```text
Bus-Booking-system/
├── backend/         # Express.js REST API, MongoDB/Mongoose models, JWT auth, Razorpay, Jest tests
├── admin-panel/     # React + Vite Super Admin Dashboard
├── driver-panel/    # React + Vite Driver Web Dashboard
├── customer-app/    # React Native (Expo) Customer Booking App
├── driver-app/      # React Native (Expo) Driver Trip & OTP App
├── database/        # Database seed script
├── e2e/             # End-to-end verification scripts
└── README.md
```

---

## Tech Stack

- **Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, Bcryptjs, Multer, Razorpay, Jest, Supertest
- **Web Dashboards:** React.js, Vite, React Router DOM, Axios, Lucide React
- **Mobile Apps:** React Native, Expo, React Navigation, AsyncStorage, Expo Notifications, Expo Image Picker

---

## Quick Start

### 1. Backend (`/backend`)

```bash
cd backend
npm install
npm run seed
npm run dev
```

Available scripts: `start`, `dev`, `seed`, `db:seed`, `seed:demo`, `db:reset`, `test`.

### 2. Driver Panel (`/driver-panel`)

```bash
cd driver-panel
npm install
npm run dev
```

Available scripts: `start`, `dev`, `build`, `preview`.

### 3. Super Admin Panel (`/admin-panel`)

```bash
cd admin-panel
npm install
npm run dev
```

Available scripts: `start`, `dev`, `build`, `preview`.

### 4. Customer & Driver Mobile Apps (`/customer-app`, `/driver-app`)

```bash
cd customer-app   # or cd driver-app
npm install
npm start         # Expo CLI (android / ios / web)
```

---

## Key Features Implemented

### Driver Panel & Driver App
- **Dashboard & Duty Status:** Live trip counters, active/inactive duty toggle, assigned vehicle summary.
- **Booking Requests & OTP Verification:** Accept/reject incoming requests, verify customer OTP, and complete trips.
- **Vehicle & Compliance Documents:** Driving Licence, RC, Fleet Insurance, and Fitness Certificate tracking.
- **Booking History & Earnings:** Chronological trip logs and payment settlement records.

### Super Admin Panel
- **Operations Dashboard:** Real-time counters across Customers, Drivers, Vehicles, Bookings, Payments, and Pending Verifications.
- **Fleet & Service Control:** Independent management for Bus, EV-Sewa, and Car services, plus driver assignment.
- **Driver Verification & Compliance:** Approve/reject KYC and vehicle compliance documents.
- **Payments, Cancellations & Policies:** Payment logs, refunds, 3% technical-glitch compensation workflow, accident insurance records, and platform policy management.
