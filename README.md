# Artist Hair Studio

Responsive salon booking web app + installable Android-friendly PWA, with Express/MongoDB backend and admin dashboard.

## Included
- Premium responsive customer website
- Service menu, pricing, appointment form and booking reference
- Server-side validation and prevention of duplicate active time slots
- Admin login, appointment list, status updates and delete
- PWA manifest (install from Chrome menu on Android)
- MongoDB persistence and JWT-protected admin endpoints

## Requirements
Node.js 18+, MongoDB (local or MongoDB Atlas).

## Run locally
1. Install dependencies from project root:
   ```bash
   npm install
   npm run install:all
   ```
2. Configure backend:
   ```bash
   cp server/.env.example server/.env
   ```
   Set a strong `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and your MongoDB connection string.
3. Start MongoDB, then run:
   ```bash
   npm run dev
   ```
4. Open http://localhost:5173. API runs at http://localhost:5000.

Admin page: click ADMIN in footer. Use credentials from `server/.env`.

## Android install
Deploy the client over HTTPS, open the site in Android Chrome, choose **Install app** or **Add to Home screen**. This produces an installable PWA; it is not a signed native APK.

## Production deployment
- Deploy `server/` to Render, Railway, or another Node host. Set all `.env` values in the host dashboard. Use MongoDB Atlas for database.
- Deploy `client/` to Vercel/Netlify. Set `VITE_API_URL` to `https://YOUR_API_HOST/api`, rebuild, and deploy.
- Set server `CLIENT_ORIGIN` to the deployed frontend origin.
- Replace the placeholder contact/address in the Contact page with the salon's real details.
- Add real salon opening hours, staff/slot capacity, cancellation policy, privacy policy, and terms before accepting public bookings.

## Important
This is a working starter application, but it is not yet a live deployed business service. Razorpay, WhatsApp/SMS notifications, email notifications, staff accounts, and native APK packaging are not connected. Do not publish with default credentials.
