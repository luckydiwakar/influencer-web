# InfluConnect

A premium marketplace for booking actors, creators, artists and speakers. The project includes a React/Vite web experience and an Express/MongoDB REST API foundation.

## Run locally

1. Install Node.js 20+ and MongoDB (or use MongoDB Atlas).
2. Copy `backend/.env.example` to `backend/.env` and supply your MongoDB connection string and JWT secret.
3. From the root, run `npm install`, then `npm run install:all`.
4. Run `npm run dev` to start both apps. The frontend runs at `http://localhost:5173`, API at `http://localhost:5000`.

Optionally seed 100 development talent profiles with `npm run seed --prefix backend`. The seeded admin login can be created through the register endpoint, then promoted to `admin` directly in MongoDB for local testing.

## Booking email notifications

Every new booking request is addressed to `luckyakey789@gmail.com`. Set `GMAIL_USER` and `GMAIL_APP_PASSWORD` in `backend/.env` to enable delivery. Create the App Password in the Gmail account's Google Account → Security → 2-Step Verification → App passwords; do not use your normal Gmail password.

## API

- `POST /api/auth/register`, `POST /api/auth/login`
- `GET /api/influencers?q=&category=&city=&page=&limit=`
- `GET /api/influencers/:slug`
- `GET|POST /api/bookings`, `PATCH /api/bookings/:id` (JWT protected)
- `POST /api/auth/refresh`, `/logout`, `/forgot-password`, `/reset-password/:token`
- `GET /api/admin/overview`, `/users`, `GET|POST /api/admin/categories` (admin JWT)
- `POST /api/payments`, `POST /api/payments/:id/verify`, `GET /api/invoices`
- `GET|POST /api/reviews/:influencerId`, `GET|POST /api/messages`, `GET|PATCH /api/notifications`

## Production extension points

The MVC API provides a payment workflow abstraction that emits a checkout order payload; connect this to Razorpay/Stripe server SDKs and verify provider signatures before production. Password-reset tokens are currently logged in development—replace that adapter with Nodemailer/your transactional provider before deployment. Add Cloudinary upload middleware and secrets only through environment variables.
