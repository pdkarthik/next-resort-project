# Holiday Resort — Next.js Resort Booking App

A full-stack resort and room booking web application built with **Next.js (App Router)**, **MongoDB**, **Mongoose**, and **NextAuth.js**. Users can register, log in, browse resort rooms, select check-in/check-out dates, and book stays, while admins can add new room listings with images.

**Live Demo:** [https://next-resort-project-ten.vercel.app](https://next-resort-project-ten.vercel.app)

---

## Features

- **Authentication & Role-Based Routing**
  - Register (`/register`), log in (`/login`), and sign out (`/api/auth/signout`) powered by **NextAuth.js v5** (Credentials provider with JWT sessions).
  - Separates standard user views from the admin dashboard based on the user's `role`.
- **Resort Rooms & Details**
  - Browse available rooms on the home page (`/`).
  - View room pricing, descriptions, amenities, discount offers, and images on `/detail/[id]`.
- **Interactive Date-Range Booking**
  - Select check-in and check-out dates using `react-date-range` (`CalendarComponent`).
  - Persist bookings to MongoDB via Next.js Server Actions (`bookingAction`).
- **Admin Dashboard**
  - Add new resort listings with title, price, offer, amenities, description, and image upload (`/admin`, `/api/admin/add-product`).

---

## Tech Stack

- **Framework:** Next.js 16 (App Router & Server Actions), React 19
- **Database:** MongoDB with Mongoose
- **Authentication:** NextAuth.js (`next-auth` v5 beta)
- **UI & Utilities:** `react-date-range`, `date-fns`, `react-loader-spinner`, CSS Modules

---

## Project Structure

```text
src/app/
├── (user)/
│   ├── detail/[id]/page.jsx    # Room details & date-range booking page
│   ├── login/page.jsx          # User login page
│   └── register/page.jsx       # User registration page
├── admin/page.jsx              # Admin dashboard (add rooms)
├── api/
│   ├── admin/
│   │   ├── add-product/route.js
│   │   └── product/[id]/route.js
│   ├── auth/[...nextauth]/route.js
│   └── users/
│       ├── route.js
│       └── [id]/route.js
├── components/                 # UI & navigation components
├── serverActions/              # Booking, login, and registration actions
├── utils/
│   ├── config/db.js            # MongoDB connection helper
│   └── models/                 # Mongoose schemas (User, Product, Booking)
├── auth.js                     # NextAuth configuration
└── page.js                     # Home page (user collection or admin view)
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pdkarthik/next-resort-project.git
cd next-resort-project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and add:

```env
MONGODB_URI=your_mongodb_connection_string
AUTH_SECRET=your_nextauth_secret
```

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the application for production |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

---

## Deployment

Deployed on **Vercel**: [https://next-resort-project-ten.vercel.app](https://next-resort-project-ten.vercel.app)

Make sure to configure `MONGODB_URI` and `AUTH_SECRET` in your Vercel project's **Environment Variables** settings.
