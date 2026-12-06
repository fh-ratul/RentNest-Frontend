# RentNest — Frontend

RentNest is a home-rental platform for Bangladesh. Tenants browse listings and
request to rent, landlords approve requests, and tenants pay rent online with
Stripe. Admins moderate users and listings.

This repository is the website. The API is in
[RentNest-backend](https://github.com/fh-ratul/RentNest-backend).

| | |
|---|---|
| **Live app** | https://rent-nest-frontend-virid-six.vercel.app |
| **Try it** | The login page has one-click demo logins for a tenant, a landlord and an admin |
| **Stack** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Zod, Leaflet, deployed on Vercel |

---

## Problems I faced and how I solved them

### 1. Keeping login tokens away from JavaScript

**Problem.** Storing JWTs in `localStorage` makes them readable by any
script on the page, so one XSS bug would leak every user's session. Calling
the API straight from the browser also needs CORS set up for cookies.

**Solution.** The browser never talks to the API. Every request goes through
a **Next.js Server Component or Server Action**, which reads the `accessToken`
from an **httpOnly cookie** and forwards it to the API. Browser JavaScript
can't read the tokens, the API URL stays on the server (`BACKEND_API_URL`,
not `NEXT_PUBLIC_`), and CORS isn't needed. The frontend works as a small
backend-for-frontend (BFF).

### 2. Expired sessions logged people out

**Problem.** The access token is short-lived. When it expired, the user was
sent back to the login page even though their refresh token was still
valid.

**Solution.** `proxy.ts` (Next.js 16's middleware) checks both tokens on every
navigation. If the access token has expired but the refresh token is still
valid, it gets a new access token from the API and sets the cookie before
the page loads, so the user doesn't notice. The same file sends logged-out
users to `/login?redirectTo=…` and keeps each role inside its own dashboard.

### 3. Every visitor shared one rate limit

**Problem.** Because all API calls come from the Next.js server, the API's
rate limiter saw **Vercel's IP address for every visitor**. One busy user
could use up the limit for everyone.

**Solution.** A small helper, `clientIpHeaders()`, reads the visitor's real IP
from `x-forwarded-for` and sends it to the API with a shared secret
(`INTERNAL_API_SECRET`). The API trusts the forwarded IP only when the
secret matches, so a visitor can't fake it. All 34 API calls use it.

### 4. Pages took 1–7 seconds to load

**Problem.** Vercel ran both the frontend and the API in the US, while the
database is in Singapore. A single page load made several round trips
across the Pacific.

**Solution.** Both projects are pinned to Vercel's Singapore region
(`"regions": ["sin1"]` in `vercel.json`), next to the database. Simple
requests went from 0.9–5.6 s to about 0.25 s.

### 5. Demo logins depended on six environment variables

**Problem.** The demo buttons needed six `DEMO_*` variables on every
deployment. If one was missing, the demo silently broke, and the demo is
the first thing a reviewer tries.

**Solution.** The seeded demo accounts are built into a server-only lookup,
so the buttons work with no setup. The environment variables can still
override them. The credentials are read only inside the server action and
never reach the browser.

### 6. Photo uploads and Vercel's 4.5 MB limit

**Problem.** Landlords first had to paste photo URLs, which often broke or
pointed to web pages instead of images. Uploading instead hit a new limit:
a Vercel function accepts at most 4.5 MB per request, and phone photos are
often bigger.

**Solution.** Photos are **resized in the browser** before upload and sent
one at a time through a server action. The API stores them on Cloudinary.
`next/image` only loads images from the known hosts (Cloudinary and
Unsplash), and a fallback is shown if an image fails to load.

### 7. Map searches and the free OpenStreetMap service

**Problem.** The listing map, the location picker and the commute widget use
OpenStreetMap's free geocoder. It allows about one request per second and
forbids search-as-you-type.

**Solution.** Places are searched only when the user presses search, never on
every keystroke. Landlords can also drop a pin on the map instead of typing
an address. The API queues and caches the lookups.

### 8. Smaller ones

- **Currency:** prices were shown in dollars. Everything is now shown in taka
  (৳), matching what Stripe charges.
- **Dark mode:** Google's sign-in button had a white box around it in dark
  mode. That's fixed.
- **Errors and empty pages:** global and per-section error boundaries, a
  custom 404 page, skeleton loaders and empty states, so a failed request
  never shows a blank screen.
- **Instant feedback:** approving or rejecting a request (landlord) and
  blocking a user (admin) update the screen immediately with React's
  `useOptimistic`, and go back if the API refuses.

---

## Features

**Everyone**
- Landing page with search, featured listings and statistics
- Browse listings with filters (city, category, price, keyword) and pagination
- Listing page with photo gallery, map, nearby places, and commute times to
  any place you search for
- Light and dark mode, responsive layout, subtle animations

**Tenants**
- Request to rent, track requests by status, pay with Stripe Checkout, leave
  a review, and see payment history

**Landlords**
- Create, edit and delete listings with photo upload and a map pin picker
- **Draft with AI:** upload photos and get a suggested title, description,
  amenities and category
- Approve or reject rental requests

**Admins**
- Overview dashboard, user management with search, pagination and
  block/unblock, and views of all listings and rentals

**Accounts**
- Sign up with email and a verification code, or with Google
- Profile and password settings

---

## How it fits together

```
Browser
   │  only talks to Next.js (httpOnly cookies, no tokens in JS)
   ▼
Next.js on Vercel (sin1)
   ├── proxy.ts            auth check, silent token refresh, role-based redirects
   ├── Server Components   load data on the server
   └── Server Actions      forms and changes
   │  forwards the cookie, the visitor's IP and a shared secret
   ▼
RentNest API (Express, sin1) ──▶ PostgreSQL, Redis, Stripe, Cloudinary, AI, OpenStreetMap
```

**Folder layout**

```
app/
├── (authGroup)/         login, register, verify-email (+ server actions)
├── (dashboardGroup)/    tenant, landlord and admin dashboards, settings
├── properties/          browse and listing detail pages
├── payments/            Stripe success and cancel pages
└── page.tsx             landing page
components/              UI by area: home, property, dashboard, map, shared, ui
service/                 getMe, logout, refreshToken
utils/                   JWT check, backend request headers
lib/                     demo accounts, helpers
types/                   shared TypeScript types
proxy.ts                 route protection and token refresh
```

`API_INTEGRATION.md` maps every page and action to the API endpoint it calls.

---

## What I would improve next

- Tests for the login, payment and landlord flows, and CI on every pull
  request
- A content security policy and stricter checks on login redirects
- A "forgot password" page once the API supports it

---

## Running it locally

**Requirements:** Node.js 20+, pnpm, and the
[RentNest API](https://github.com/fh-ratul/RentNest-backend) running locally
or deployed.

```bash
git clone https://github.com/fh-ratul/RentNest-Frontend.git
cd RentNest-Frontend
pnpm install
```

Create `.env.local`:

| Variable | What it is |
|---|---|
| `BACKEND_API_URL` | API base URL with no trailing slash, for example `http://localhost:5000` |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | The same values as the API, so `proxy.ts` can check tokens |
| `INTERNAL_API_SECRET` | The same value as the API, so it trusts the forwarded visitor IP |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Optional, for Google sign-in |

Then:

```bash
pnpm dev     # http://localhost:3000
pnpm build   # production build
pnpm lint
```
