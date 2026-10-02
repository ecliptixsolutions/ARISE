# Arise Healthcare Solutions — API Flow Report

> **Covers two flows:** Contact Form Submission & Admin Login  
> **Generated:** September 19, 2026

---

## 1. Contact Form Submission Flow

### Step-by-step

```
User fills form
    ↓
Client-side Zod validation (browser)
    ↓
POST /api/enquiries  (no auth required — public endpoint)
    ↓
Server validates & sanitizes input
    ↓
MySQL transaction: INSERT enquiry + INSERT notification + INSERT change_log
    ↓
API returns 201 { id }
    ↓
Frontend shows Thank You screen
    ↓
WhatsApp opens with pre-filled message (non-blocking)
```

---

### Stage 1 — Frontend Validation (`src/routes/contact.tsx`)

Before anything is sent to the server, the form data is run through a **Zod schema**:

| Field          | Rule                                    |
|----------------|-----------------------------------------|
| `name`         | Required, min 2 chars, max 120          |
| `email`        | Valid email format, max 200             |
| `mobile`       | Optional, max 20                        |
| `organisation` | Optional, max 200                       |
| `subject`      | Optional, max 200                       |
| `message`      | Required, min 5 chars, max 2000         |

If validation fails → `toast.error()` is shown and the network call is **aborted**.

An extra field `enquiry_type: "contact_page"` is added to the payload before sending.

---

### Stage 2 — HTTP Request (`src/integrations/mysql/client.ts`)

`apiPost("/api/enquiries", payload)` sends:

```
POST https://<VITE_HOSTINGER_API_URL>/api/enquiries
Content-Type: application/json
(no Authorization header — user is not logged in)
(no x-arise-secret — that header is server-side only)
```

The `POST /api/enquiries` path is on the **public allowlist** in `server.js`, so no secret or auth token is required.

---

### Stage 3 — API Server Handler (`hostinger-api/routes/content.routes.js`)

1. **Sanitization** — all strings are trimmed and capped at their max lengths via `str()`. Email is lowercased.
2. **Server validation** — returns `400` if `name`, `email`, or `message` are missing or if the email format is invalid (regex check).
3. **MySQL transaction** — two inserts happen atomically:
   - `INSERT INTO enquiries` — stores the full submission with a new UUID, status defaults to `'new'`, `is_read` defaults to `0`.
   - `INSERT INTO notifications` — creates a `new_enquiry` notification so the admin panel can surface it.
   - `INSERT INTO change_log` — records that a notification row was inserted; this is what the admin polling endpoint watches.
4. **Response** — `201 { id: <uuid> }` on success. `500 { error: 'Could not submit enquiry' }` on any DB error.

> **No email is sent to the admin on contact form submission.** The only notification mechanisms are the `notifications` table entry and the WhatsApp redirect on the frontend.

---

### Stage 4 — Admin Sees the Enquiry (Real-time Polling)

The admin shell polls `GET /api/poll?since=...&tables=notifications,...` **every 8 seconds** (`src/routes/_authenticated/route.tsx`).

When the change_log row appears:
- React Query caches for `admin-notifications` and `admin-stats` are **invalidated**.
- A **toast notification** pops up: **"New Enquiry Received"**.
- The admin can open the enquiry from the Enquiries panel and mark it read or add a note.

---

### Database Tables Written

| Table           | What gets written                                               |
|-----------------|-----------------------------------------------------------------|
| `enquiries`     | Full form data + status `new` + is_read `0`                    |
| `notifications` | `type=new_enquiry`, `related_table=enquiries`, `related_id=<uuid>` |
| `change_log`    | Tracks the notification insert for the polling endpoint         |

---

---

## 2. Admin Login Flow

### Step-by-step

```
Admin enters email + password
    ↓
POST /api/auth/login  (rate limited: 20 attempts / 15 min / IP)
    ↓
Lookup user in DB (JOIN user_roles)
    ↓
bcrypt.compare(password, hash)
    ↓
Check: account active? Role = admin or staff?
    ↓
Load staff permissions
    ↓
Sign JWT (HS256, 24h TTL)
    ↓
Store session in DB (token_hash = SHA-256 of JWT)
    ↓
Write audit log (success)
    ↓
Send login alert email (via Resend API — non-blocking)
    ↓
Return { token, user } → stored in localStorage
    ↓
Navigate to /admin
```

---

### Stage 1 — Frontend (`src/routes/admin.login.tsx`)

1. `handleLogin()` calls `signIn(email.trim(), password)` from `src/integrations/mysql/auth.ts`.
2. `signIn()` posts to `POST /api/auth/login`.
3. On success → `setSessionToken(data.token)` stores the JWT in `localStorage` under `arise_session_token`.
4. `navigate({ to: "/admin" })` redirects to the admin dashboard.

---

### Stage 2 — API Login Handler (`hostinger-api/routes/auth.routes.js`)

**Rate limiter:** Max **20 login attempts per 15 minutes per IP** using `express-rate-limit`.

| Step | What happens |
|------|-------------|
| 1 | Extract `email` and `password` from request body. Return `400` if either is missing. |
| 2 | Capture `clientMeta` — IP address (prefers Cloudflare `cf-connecting-ip` header) and User-Agent for audit logging. |
| 3 | Query `users JOIN user_roles WHERE email = ?` — fetches `id`, `email`, `password_hash`, `full_name`, `is_active`, `role` (only `admin` or `staff`). |
| 4 | `bcrypt.compare(password, hash)` — 12 rounds. If user doesn't exist, `valid = false` (no timing shortcut that leaks user existence). |
| 5 | **Failure path:** Write audit row (`success=0`). Return `401 { error: 'Invalid credentials' }`. |
| 6 | Check `is_active`. Return `403` if account is disabled. |
| 7 | Check `role` is `admin` or `staff`. Return `403` if not. |
| 8 | Load `staff_permissions` — array of named permissions (e.g. `enquiries`, `services`, etc.). |
| 9 | **Sign JWT** — `HS256` signed with `SESSION_SECRET` env var (must be ≥ 32 chars). Payload: `{ sub, email, role, name }`. Expiry: **24 hours**. |
| 10 | **Create session row** — `SHA-256(token)` stored as `token_hash` in the `sessions` table. Raw JWT is **never stored**. |
| 11 | Write audit row (`success=1`, `event_type=login_success`). |
| 12 | Send **login alert email** to admin's own address via Resend API (non-blocking — if Resend is not configured it silently skips). |
| 13 | Return `200 { token, user: { id, email, fullName, role, isAdmin, isStaff, permissions } }`. |

---

### Stage 3 — Session Storage (`hostinger-api/auth.js`)

The `sessions` table stores:

| Column       | Value                                |
|--------------|--------------------------------------|
| `id`         | New UUID                             |
| `user_id`    | FK → users                           |
| `token_hash` | SHA-256 of the JWT (not the raw JWT) |
| `expires_at` | now + 24 hours (UTC)                 |
| `user_agent` | Browser/device string                |
| `ip_address` | Client IP                            |

Sessions are **pruned every hour** by a `setInterval` in `server.js` that deletes rows where `expires_at <= UTC_TIMESTAMP()`.

---

### Stage 4 — Protected Route Guard (`src/routes/_authenticated/route.tsx`)

Every time the admin navigates to a protected page, `beforeLoad` runs:

1. **`hasStoredSession()`** — synchronous localStorage check. Redirects to `/admin/login` immediately if no token found (no network call needed).
2. **`getUser()`** — calls `GET /api/auth/me`, which runs through `requireAuth` middleware.
3. Checks `role` is `admin` or `staff`. Redirects to `/admin/login?denied=1` if not.

---

### Stage 5 — Token Validation on Every Request (`hostinger-api/middleware.js`)

`requireAuth` middleware runs on every protected API endpoint:

1. Reads `Authorization: Bearer <token>` header.
2. Returns `401` if header is missing.
3. Calls `validateSession(token)`:
   - Computes `SHA-256(token)` → queries `sessions JOIN users LEFT JOIN user_roles WHERE token_hash = ? AND expires_at > UTC_TIMESTAMP()`.
   - Returns `null` if session not found, expired, or user is inactive.
   - Returns `{ userId, email, fullName, role, sessionId }` — attached to `req.user` for downstream handlers.

`requirePermission(permission)` additionally checks:
- **Admins** always pass.
- **Staff** must have the specific permission in `staff_permissions` AND their profile must be active.

---

### Stage 6 — Logout (`src/integrations/mysql/auth.ts`)

`signOut()`:
1. Calls `POST /api/auth/logout` → server deletes the session row (`DELETE FROM sessions WHERE token_hash = ?`).
2. `clearSessionToken()` → removes `arise_session_token` from localStorage.

---

### Security Summary

| Concern                   | Implementation                                                   |
|---------------------------|------------------------------------------------------------------|
| Password storage          | bcrypt at 12 rounds                                              |
| Token storage (server)    | SHA-256 hash only — raw JWT never in DB                         |
| Token storage (client)    | `localStorage` under `arise_session_token`                      |
| Rate limiting             | 20 attempts / 15 min / IP on login; 5 / hour on password reset  |
| Audit trail               | `admin_login_audit` table — every attempt logged (success + fail) |
| Login alert               | Email sent via Resend API after every successful login           |
| Role enforcement          | Checked at login AND on every protected request via middleware   |
| API secret (server-side)  | `x-arise-secret` header — Cloudflare Worker → API only; never from browser |
| Session expiry            | 24 hours; pruned hourly server-side                             |
| Timing attack mitigation  | Constant-time comparison for API secret; bcrypt for passwords    |

---

## Quick Reference — Key Files

| File | Purpose |
|------|---------|
| `src/routes/contact.tsx` | Contact form UI + submit logic + WhatsApp redirect |
| `src/routes/admin.login.tsx` | Admin login/forgot/reset password UI |
| `src/integrations/mysql/auth.ts` | `signIn`, `signOut`, `getUser`, `hasStoredSession` |
| `src/integrations/mysql/client.ts` | `apiPost`, `apiGet`, JWT header injection |
| `src/routes/_authenticated/route.tsx` | Protected route shell — auth guard + 8s polling |
| `hostinger-api/routes/auth.routes.js` | `POST /login`, `POST /logout`, `GET /me`, password reset |
| `hostinger-api/routes/content.routes.js` | `POST /enquiries` and all other content endpoints |
| `hostinger-api/auth.js` | JWT sign/verify, bcrypt, session create/validate/destroy |
| `hostinger-api/middleware.js` | `requireAuth`, `requirePermission`, `requireApiSecret` |
| `hostinger-api/schema.sql` | Full MySQL schema — all tables |
| `hostinger-api/server.js` | Express setup, route mounting, public path allowlist |
