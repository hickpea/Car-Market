# 🚗 Car Market

## 📌 Project Description
Car Market is a web application where users can explore cars, view basic details (like model introductions and release years), and access services such as garage management, news updates, and promotional offers.  

The goal is to provide a simple, user‑friendly platform for car enthusiasts and buyers.

---

## 🛠️ Technologies Used
- **Node.js + Express.js** → Backend routing and API handling  
- **MongoDB Atlas** → Database for storing car details, users, and services  
- **React / Vite** → Frontend UI for dynamic pages  
- **EJS / Express Layouts** → Server‑side rendering for static sections  
- **CSS / Bootstrap** → Styling and responsive design  

---

## ✨ Features
- **Home Page** → Navigation bar with links to Market, Garage, Services, News  
- **Car Listings** → Basic images and info (e.g., Toyota Innova introduced in 2004)  
- **Favorites / Garage** → Save cars to your personal garage  
- **News Section** → Add and view automotive news  
- **Footer** → Copyright notice and external links  

---

## 📂 Project Structure

## Authentication

Account records and sessions are stored in MongoDB. Configure
`MONGODB_URI` in `.env` to connect the application to your database. Passwords
created during sign-up are hashed before storage, session tokens and pending
OTP codes are stored as hashes. Email and SMS signup verification is temporarily
disabled; new accounts are created directly from the supplied email or phone.
State-changing requests require a signed CSRF token. Set `CSRF_SECRET` to a
random value of at least 32 bytes to keep token signatures stable across server
restarts or multiple app instances; otherwise a temporary key is generated at
startup. Cross-origin requests are denied by default; set `CORS_ORIGINS` to a
comma-separated list of exact trusted origins if a separate frontend needs API
access.
Submitted form fields and route IDs are checked server-side with
`express-validator` before they are processed.
Phone numbers must use E.164 format (for example, `+14155552671`). Existing
users can continue using Google sign-in with the same verified email address.
New accounts choose a User, Buyer, or News Composer role. Users can buy and sell
through `/marketplace`; Buyers also manage a garage and can access Services.
Services provides ten demo checks. Each check asks for a make/model and year,
then shows a random fictional result; it does not query vehicle, government,
insurance, or diagnostic records.
News Composers can publish, edit, and delete their own articles but do not have
market, garage, or Services access. Articles are shown on the home page.
News stories can include up to five JPEG, PNG, or WebP images (5 MB each), shown
on the home page and article detail page.
News Composer is currently selectable during public signup. Signed-in Users and
Buyers can like and comment on stories; each page visit increments its view
count. Comment authors can delete their own comments.
The home news feed shows eight stories per page, and News Manager paginates
stories while keeping the author totals across all pages. News Manager uses
Tabulator for sortable, responsive story rows. Redirects after news actions
show one-time flash notifications stored with the signed-in MongoDB session.

## API tokens

The website continues to use its existing MongoDB-backed cookie sessions. For
API clients, set `JWT_SECRET` to a random secret of at least 32 bytes. The
`POST /api/auth/token` endpoint accepts a JSON `email` and `password` for an
account with a password and returns a short-lived (15-minute) bearer token.
Send it as `Authorization: Bearer <token>` to `/api/*` endpoints; `GET /api/me`
returns the authenticated account. API routes use bearer authentication instead
of CSRF cookies. Requests from browser origins still need to be listed in
`CORS_ORIGINS`. Never commit the JWT secret or include it in client-side code.

Configure email delivery with `SMTP_HOST`, `SMTP_PORT`, and `SMTP_FROM`. Set
`SMTP_SECURE=true` when the SMTP server requires TLS. SMTP providers using
username/password authentication can use `SMTP_USER` and `SMTP_PASSWORD`.

For a personal Outlook.com sender, Outlook requires OAuth rather than SMTP
basic authentication. Register an app in Microsoft Entra with support for
personal Microsoft accounts, enable public client flows, and add the delegated
`SMTP.Send` permission for Office 365 Exchange Online. Set the following in
`.env` (use the same Outlook address for `SMTP_USER` and `SMTP_FROM`):

```env
SMTP_HOST=smtp-mail.outlook.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-address@outlook.com
SMTP_FROM=your-address@outlook.com
SMTP_OAUTH_CLIENT_ID=your-app-client-id
```

With the client ID set, run `node scripts/get-outlook-refresh-token.js` and
complete Microsoft’s device sign-in using the same Outlook account. Add the
printed `SMTP_OAUTH_REFRESH_TOKEN` line to `.env`. Keep the refresh token
private; it is a credential. Do not set `SMTP_PASSWORD` for this Outlook OAuth
configuration. Restart the server after changing environment variables.

Phone verification uses Twilio Verify so Twilio sends its standard verification
message instead of a custom SMS body. Create a Verify Service in the Twilio
Console, configure its SMS code length as six digits, then set
`TWILIO_ACCOUNT_SID` and the Verify Service SID (`VA...`) as
`TWILIO_VERIFY_SERVICE_SID` in `.env`. Authenticate with either
`TWILIO_AUTH_TOKEN` or an API Key SID and secret in
`TWILIO_API_KEY_SID` and `TWILIO_API_KEY_SECRET`. Trial accounts still require
the target number to be a verified recipient on the same Twilio account.
`TWILIO_PHONE_NUMBER` is not used by Verify. Set `OTP_SECRET` to a
random secret of at least 32 bytes to securely hash email OTPs before they are
stored (32 bytes is 256 bits). Generate one with
`node --input-type=module -e "import { randomBytes } from 'node:crypto'; console.log(randomBytes(32).toString('hex'))"`
and store it only in the environment, never in source control. Restart the
server after changing environment variables; the development watcher also
restarts when `.env` changes.

Before deploying phone-only signup to an existing database, run
`node scripts/migrate-user-identity-indexes.js` against the intended database.
This only updates the unique indexes for optional email and phone identities;
it does not delete user records.

To enable Google sign-in, create an OAuth 2.0 Web application credential in
Google Cloud Console. Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and
`GOOGLE_CALLBACK_URL` in `.env`; register the exact callback URL with Google.
For local development, the callback URL is
`http://localhost:3000/auth/google/callback`.

Signed-in users can update their name and profile photo on `/profile`. Google
profile photos are used by default when Google provides one; uploading a photo
on the profile page replaces it. The account photo in the navigation opens the
Profile and Log out menu.

Buyer accounts have a private `/garage` where they can save car details and
upload a JPEG, PNG, or WebP photo. Users can publish sale listings directly
from `/marketplace`, relist cars they own, and remove a listing without losing
the car from their owned-car inventory. Listings show the owner's name and
profile photo. Public sale listings are visible without signing in and appear
in Search and Filter results. Garage records and listing management are scoped
to their owner.

Each account starts with a $10,000 demo bank balance. Market listings require
an asking price; buyers and sellers can negotiate offers in real time. An
accepted offer atomically transfers payment, records both bank entries, and
moves the car into the buyer's garage. Purchase settlement requires MongoDB
transactions (a replica set or MongoDB Atlas).
