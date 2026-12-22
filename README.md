# NovaLearn — Learning Management System

NovaLearn is a full-stack learning platform with a Vue 3 frontend and a Node.js/Express + MySQL backend. It combines course delivery, assessments, gamification, certificates and payments in one system for educators and students.

## Features

- **Courses & curriculum** — structured lessons with rich-text content, downloadable PDFs and video lectures
- **Video progress tracking** — watch percentage is tracked and lessons auto-complete at a viewing threshold
- **Assessments & quizzes** — MCQ/mock-exam engine with attempt tracking and automatic pass/fail evaluation
- **Gamification** — XP rewards (assessments, curriculum reads) and a global leaderboard
- **Payments & premium content** — Razorpay and Stripe integrations for subscriptions and premium gating (notes, solved papers)
- **Certificates** — PDF certificates generated with PDFKit on course completion
- **Accounts & roles** — JWT authentication, password recovery, and role-based access (Admin / Student), with an admin-approval flow for new registrations
- **Admin tools** — content upload and course management pages

## Tech Stack

**Frontend** (`frontend/`)

- Vue 3 (Composition API) + Vite
- Vue Router
- Tailwind CSS 4
- PrimeVue components
- Axios

**Backend** (`backend/`)

- Node.js + Express 5
- MySQL (`mysql2`)
- JWT (`jsonwebtoken`) + `bcrypt` for auth
- `multer` for file uploads, `pdfkit` for certificates
- Razorpay + Stripe for payments

## Project Structure

```
novalearn/
├── frontend/
│   ├── src/
│   │   ├── pages/       # Home, Login, Register, CourseDetails,
│   │   │                # Quiz, Pricing, Profile, Upload, …
│   │   ├── router/      # Vue Router routes
│   │   └── services/    # API client (api.js)
│   └── vite.config.js
└── backend/
    ├── config/          # Database configuration
    ├── middleware/      # Auth + admin middleware
    ├── migrate.js       # Database migration helper
    └── server.js        # API server entry point
```

## Getting Started

Prerequisites: Node.js 18+, MySQL Server (or XAMPP), Git.

### 1. Clone

```bash
git clone https://github.com/DigiSuru/novalearn.git
cd novalearn
```

### 2. Database

Create a MySQL database (for example `student_platform`) and run the migration helper in `backend/migrate.js` as needed for your setup.

### 3. Backend

```bash
cd backend
npm install
```

Create a `backend/.env` file with your own values (never commit real secrets):

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=student_platform
JWT_SECRET=your_jwt_secret
ADMIN_SECRET=your_admin_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
```

Then start the API:

```bash
npm run dev     # development (nodemon)
npm start       # production
```

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The API base URL is configured in `frontend/src/services/api.js`.

## Admin Setup

With `ADMIN_SECRET` set in `backend/.env`, visit `/admin-setup` on the frontend and register using that secret to create the master admin account.

## Deployment Notes

- **Backend:** deploy the `backend/` directory to a Node host (e.g. Render), start command `node server.js`, and set all environment variables on the host.
- **Frontend:** deploy the `frontend/` directory to a static host (e.g. Vercel/Netlify), build with `npm run build`, publish `dist/`, and add a SPA rewrite (`/* → /index.html`). Point `frontend/src/services/api.js` at the deployed API URL.

## License

Proprietary — built for educational deployment. All rights reserved.
