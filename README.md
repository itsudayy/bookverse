# 📚 Bookverse — Digital Library, Community & Bookstore Platform

<p align="center">
  <a href="https://bookverse-frontend-seven.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Live_Demo-00E5FF?style=for-the-badge&logo=vercel&logoColor=060D1A" alt="Live Demo" />
  </a>
  <a href="https://github.com/itsudayy/bookverse" target="_blank">
    <img src="https://img.shields.io/badge/Repository-0B192C?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub Repo" />
  </a>
  <img src="https://img.shields.io/badge/React_19-0B192C?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Framer_Motion-0B192C?style=for-the-badge&logo=framer&logoColor=00E5FF" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Express-0B192C?style=for-the-badge&logo=express&logoColor=FFFFFF" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-0B192C?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Firebase-0B192C?style=for-the-badge&logo=firebase&logoColor=FFCA28" alt="Firebase" />
</p>

## 📖 Project Overview

**Bookverse** is a full-stack digital library, community book-exchange, and online bookstore platform designed for avid readers. Users can explore thousands of books across 25+ genres, borrow titles instantly into their personal library, buy books from the integrated store using Stripe Checkout, participate in community book listings, write reviews, earn reward points, and manage wishlists — backed by a comprehensive Admin panel.

---

## 📸 Screenshot

<p align="center">
  <img src="./assets/preview.jpg" alt="Bookverse Homepage Screenshot" width="100%" />
</p>

---

## ✨ Key Features

- **Digital Library & Instant Borrowing:** Browse the full collection by genre, search titles, view detailed book pages, and track active/past borrows in `MyLibrary`.
- **Bookstore, Cart & Stripe Checkout:** Dedicated online bookstore (`Store`, `StoreBookDetails`), persistent shopping cart, secure Stripe payment flow, and `Orders` history.
- **Community Book Hub:** Discover and interact with community-shared books (`Community`, `CommunityBookDetails`) alongside reader reviews (`MyReviews`).
- **Wishlist, Reward Points & Notifications:** Save favorite books to a personal `Wishlist`, earn engagement points via the `/api/points` system, and receive real-time activity notifications.
- **Smooth Animated UI:** Fluid page transitions and micro-interactions powered by Framer Motion and Tailwind CSS.
- **Admin Management & Stats Dashboard:** Manage catalog inventory, users, borrows, and platform analytics (`/api/stats`) with a guided one-time `AdminSetup` bootstrap flow.

---

## 🛠️ Main Technologies Used

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, React Router v7, Tailwind CSS v3, Framer Motion, Axios, React Icons |
| **Backend** | Node.js, Express 4, Mongoose, MongoDB |
| **Authentication & Rules** | Firebase Auth, Firebase Admin SDK, Firestore Rules |
| **Payments** | Stripe Checkout |
| **Deployment** | Vercel (Frontend & Backend) |

### 💡 Why These Technologies Were Chosen

- **React 19 + Framer Motion + Tailwind CSS:** Book discovery thrives on visual polish — Framer Motion enables smooth card reveals and modal transitions while Tailwind keeps typography and dark-theme styling consistent across 20 pages.
- **Express + MongoDB (Mongoose):** Modularized into 9 controllers and 13 dedicated API route groups (`books`, `borrow`, `store`, `cart`, `checkout`, `community`, `reviews`, `wishlist`, `points`, `notifications`, `stats`, `auth`, `admin`), making it easy to scale each domain independently.
- **Firebase Auth + Admin SDK:** Simplifies user onboarding and token management while keeping protected endpoints (`borrow`, `cart`, `admin`, `checkout`) strictly verified on the server.
- **Stripe:** Provides a reliable, secure checkout pipeline for bookstore orders without storing sensitive payment data.

---

## 📦 Dependencies

### Frontend (`frontend/package.json`)
- `react` (`^19.2.8`) & `react-dom` (`^19.2.8`) — UI framework
- `react-router-dom` (`^7.18.2`) — Client-side routing
- `framer-motion` (`^13.1.0`) — Declarative animations & transitions
- `axios` (`^1.19.0`) — API communication
- `firebase` (`^12.18.0`) — Authentication & client SDK
- `react-icons` (`^5.7.0`) — Icon library
- **Dev Dependencies:** `vite` (`^8.2.0`), `@vitejs/plugin-react` (`^6.0.4`), `tailwindcss` (`^3.4.19`), `postcss`, `autoprefixer`, `oxlint` (`^1.75.0`)

### Backend (`backend/package.json`)
- `express` (`^4.19.2`) — REST API framework
- `mongoose` (`^8.5.0`) — MongoDB ODM
- `firebase-admin` (`^12.7.0`) — Server-side auth verification
- `stripe` (`^22.5.0`) — Bookstore checkout payments
- `cors` (`^2.8.5`) — Cross-origin resource sharing
- `dotenv` (`^16.4.5`) — Environment configuration
- **Dev Dependencies:** `nodemon` (`^3.1.4`)

---

## 🚀 Local Setup & Run Guide

### Prerequisites
- **Node.js** `v18+`
- **MongoDB** (local or MongoDB Atlas)
- **Firebase** project (Web App + Service Account)
- **Stripe** test secret key

### 1. Clone the Repository
```bash
git clone https://github.com/itsudayy/bookverse.git
cd bookverse
```

### 2. Configure & Run the Backend
```bash
cd backend
npm install
```
Create a `.env` file in `backend/` (based on `backend/.env.example`):
```env
PORT=5050
MONGO_URI=your_mongodb_connection_string
CLIENT_URL=http://localhost:5173
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_client_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
ADMIN_SECRET=your_admin_bootstrap_secret
STRIPE_SECRET_KEY=sk_test_...
```
*(Optional)* Seed the library and store databases:
```bash
npm run seed
npm run seed:store
```
Start the backend server:
```bash
npm run dev
```

### 3. Configure & Run the Frontend
Open a new terminal:
```bash
cd frontend
npm install
```
Create a `.env` file in `frontend/` (based on `frontend/.env.example`):
```env
VITE_API_URL=http://localhost:5050/api
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```
Start the frontend dev server:
```bash
npm run dev
```
Visit **`http://localhost:5173`** in your browser.

---

## 🧩 Challenges Faced & How They Were Solved

1. **Unifying Three Distinct Experiences (Library Borrowing, Community Exchange & Paid Bookstore)**
   - *Challenge:* Keeping borrowing logic, community listings, and paid e-commerce cart/order flows cleanly separated without duplicating user or book state.
   - *Solution:* Designed modular route/controller layers (`books`, `borrow`, `store`, `community`, `cart`, `checkout`) backed by clean Mongoose schemas and shared Firebase-authenticated user profiles.
2. **Preventing Double-Borrows & Keeping Inventory Accurate**
   - *Challenge:* Concurrent borrow requests or repeated clicks could corrupt available book copy counts.
   - *Solution:* Enforced server-side availability checks and duplicate-borrow guards inside the `borrow` controller before decrementing stock and creating a `Borrow` record.
3. **Keeping Rich Animations Smooth on Large Book Grids**
   - *Challenge:* Animating dozens of book cards simultaneously with Framer Motion caused frame drops on lower-end devices.
   - *Solution:* Optimized Framer Motion transitions using GPU-accelerated `transform`/`opacity` properties and lightweight viewport triggers so scrolling remains silky smooth.

---

## 🔗 Live & Relevant Links

- 🌐 **Live Application:** [https://bookverse-frontend-seven.vercel.app/](https://bookverse-frontend-seven.vercel.app/)
- 💻 **GitHub Repository:** [https://github.com/itsudayy/bookverse](https://github.com/itsudayy/bookverse)
- 👤 **Author Portfolio:** [https://uday-barua-portfolio.vercel.app/](https://uday-barua-portfolio.vercel.app/)
- 💼 **LinkedIn:** [https://www.linkedin.com/in/udaybarua](https://www.linkedin.com/in/udaybarua)
- 📫 **Contact:** [udaybarua333@gmail.com](mailto:udaybarua333@gmail.com)
