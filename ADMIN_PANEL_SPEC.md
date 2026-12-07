# Admin Panel Specification — Smart Computer & Education Institute

This document is a complete, code-verified specification of the admin panel in this codebase (`e:\Git\SMART-Website`). Every claim, route, field name, validation rule, and UI label is taken directly from the source files.

---

## A. File Map

```text
SMART-Website/
├── server.js                  # Express app, middleware pipeline, all public & admin API routes, error handler
├── package.json               # Dependencies and npm scripts (start, dev, hash-password, test)
├── .env.example               # Documented environment variable names (no secrets)
├── lib/
│   ├── auth.js                # Password verification, bcrypt hashing, JWT session cookies, auth middleware
│   ├── db.js                  # Local JSON file database (data/<collection>.json) with per-collection lock
│   └── blobStorage.js         # Upload storage abstraction (Vercel Blob when token set, else local disk)
├── admin/
│   ├── admin.css              # Shared admin panel styles, design tokens, layout, modals, tables, badges
│   ├── admin.js               # Shared admin JS: 401 fetch wrapper, sidebar, toasts, modals, logout, change password, unread badge
│   ├── dashboard.html         # Dashboard UI: 9 stat cards, 3 recent activity panels, 8 quick action links
│   ├── dashboard.js           # Fetches 8 admin endpoints to populate dashboard stats, badges, and recent lists
│   ├── inquiries.html         # Inquiries management UI: status filter chips, search, table, detail modal
│   ├── inquiries.js           # Inquiries CRUD/status logic, auto-mark-read, mailto & WhatsApp reply links
│   ├── applications.html      # Job applications UI: status filter chips, search, table, detail modal, cleanup modal
│   ├── applications.js        # Applications list, detail view, CV download links, status update, delete, bulk cleanup
│   ├── popups.html            # Site popups UI: filter chips, search, table, add/edit modal, preview modal
│   ├── popups.js              # Popups CRUD, source switching (custom/offer/notice), scheduling, priority reordering
│   ├── settings.html          # Settings UI: contact info, weekly hours, holiday notice, categories, divisions, footer & social links
│   ├── settings.js            # Settings form handlers, category/division CRUD, custom social links & icon upload
│   ├── services.html          # Services management page (replaces legacy courses.html)
│   ├── services.js            # Services CRUD, photo upload, category chip filtering
│   ├── courses.html           # Legacy HTML redirect to services.html
│   ├── courses.js             # Legacy unused script referencing /api/courses
│   ├── offers.html            # Offers & flyers management page
│   ├── offers.js              # Offers CRUD, photo upload, status filtering
│   ├── careers.html           # Job openings & career divisions management page
│   ├── careers.js             # Careers CRUD, photo upload, division management
│   ├── gallery.html           # Campus photo gallery management page
│   ├── gallery.js             # Gallery photo CRUD & upload
│   ├── notices.html           # Notices management page
│   ├── notices.js             # Notices CRUD & publish/draft toggle
│   ├── testimonials.html      # Student testimonials management page
│   ├── testimonials.js        # Testimonials CRUD & photo upload
│   ├── about.html             # About Us singleton text, photo slots, and custom sections page
│   └── about.js               # About Us form, 5 photo slot uploads, custom sections CRUD
├── public/
│   ├── login.html             # Admin login page (email, password, remember me checkbox)
│   ├── login-client.js        # Submits POST /api/login, handles ?passwordChanged=1 banner
│   ├── Contact.html           # Public contact page with #inquiryForm and contact_pref honeypot
│   ├── Career.html            # Public careers page with job application modal and Turnstile container
│   ├── career.js              # Public job listing, Turnstile init, CV upload & POST /api/public/applications
│   ├── index.html             # Public home page containing #sitePopupOverlay markup
│   ├── popup.js               # Public popup queue runner (GET /api/public/site-popups, frequency rules)
│   ├── script.js              # Public shared JS: applyContactSettings(), applyFooterSocialLinks(), inquiry form submit
│   ├── Timeshift.html         # Public schedule/hours page populated dynamically
│   └── timeshift.js           # Fetches /api/public/settings for live open/closed status & nextHoliday popup
├── data/                      # JSON collections read/written by lib/db.js (plus adminAuth.json on password change)
│   ├── applications.json
│   ├── careerCategories.json
│   ├── careers.json
│   ├── categories.json
│   ├── gallery.json
│   ├── inquiries.json
│   ├── notices.json
│   ├── offers.json
│   ├── popups.json
│   ├── services.json
│   ├── settings.json
│   └── testimonials.json
└── scripts/
    ├── hash-password.js       # CLI helper (`npm run hash-password`) generating bcrypt cost-12 hash
    └── test_careers.js        # Test script for careers
```

> **Note on `models/`:** NOT FOUND IN CODEBASE. There are no Mongoose/ORM model files; schemas and validation are defined inline in `server.js` route handlers and stored as plain JSON objects via `lib/db.js`.

---

## B. Sections 1–8

### 1. Authentication & Session

#### Overview
Single-admin authentication backed by environment variables (`ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH`, `JWT_SECRET`) and an optional DB-stored password override (`adminAuth` collection). Sessions are stored in an `httpOnly`, `sameSite: "strict"` JWT cookie named `smart_admin_session`.

#### UI
- **Login page (`public/login.html` + `public/login-client.js`):**
  - Heading: `Login`
  - Email input (`#Username`, `type="email"`, label `Email`, required)
  - Password input (`#Password`, `type="password"`, label `Password`, required)
  - Checkbox: `#rememberMe` (`Remember me`)
  - Link: `Forgot password?` (`href="#"` — non-functional placeholder)
  - Submit button: `.login-btn` (`Login`, changes to `Logging in...` while submitting)
  - Error spans: `#error-username`, `#error-password`, `#error-general`
  - Banner: If URL has `?passwordChanged=1`, injects green notice `"Password updated. Please log in with your new password."` and strips the query string via `history.replaceState`.
- **Topbar Account Popup & Change Password Modal (`admin/admin.js` + `admin/dashboard.html` etc.):**
  - Clicking `#topbarAvatar` toggles `#logoutPopup` showing `Admin User`, `admin@smartinstitute.com` (hardcoded in HTML), a `Change password` button (`#changePasswordBtn`, injected dynamically by `admin/admin.js`), and `Sign out` (`#logoutBtn`).
  - `#changePasswordModalOverlay` (injected by `admin/admin.js`) has fields `#currentPassword`, `#newPassword`, `#confirmPassword`, inline validation errors, `Cancel`, and `Update password`.

#### API Table
| Method & Path | Auth | Rate Limit | Request Body | Response | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST /api/login` | Public | 8 req / 15 min / IP (`loginLimiter`) | `{ email, password, remember }` | `200 { ok: true }` + `Set-Cookie`; `400`; `401 { error: "Incorrect email or password." }`; `429` | `server.js → app.post("/api/login")` |
| `POST /api/logout` | Public | None | None | `200 { ok: true }` + clears cookie | `server.js → app.post("/api/logout")` |
| `POST /api/change-password` | `requireApiAuth` | 6 req / 10 min / IP (`changePasswordLimiter`) | `{ currentPassword, newPassword, confirmPassword }` | `200 { ok: true, message: "Password updated. Please log in again." }` + clears cookie; `400`; `401` | `server.js → app.post("/api/change-password")` |

#### Data Schema (`adminAuth` collection, singleton `id: "credentials"`)
Stored in `data/adminAuth.json` only after the admin changes their password via `/api/change-password`.

| Field | Type | Required | Default / Validation | Source |
| :--- | :--- | :--- | :--- | :--- |
| `id` | string | Yes | `"credentials"` | `lib/auth.js → CREDENTIALS_ID` |
| `passwordHash` | string | Yes | bcryptjs hash, cost `12` (`BCRYPT_COST = 12`) | `lib/auth.js → changePassword()` |
| `updatedAt` | string (ISO 8601) | Yes | `new Date().toISOString()`, used as token cutoff | `lib/auth.js → changePassword()`, `getSession()` |

#### Flow Steps
1. **Login (`POST /api/login`):**
   - `verifyCredentials(email, password)` (`lib/auth.js`) checks `!misconfigured` (`JWT_SECRET` and `ADMIN_EMAIL` must be set), compares `email.trim().toLowerCase() === ADMIN_EMAIL`.
   - `getActivePasswordHash()` checks `db.findOne("adminAuth", "credentials")` first; if absent, falls back to `process.env.ADMIN_PASSWORD_HASH`.
   - `bcrypt.compare(password, hash)` verifies password.
   - `createSessionCookie(res, email, remember)` signs JWT `{ sub: email, iatMs: Date.now() }` with `JWT_SECRET` and `expiresIn` = `8 * 60 * 60` seconds (8 hours) or `30 * 24 * 60 * 60` seconds (30 days if `remember` is truthy).
   - Sets cookie `smart_admin_session` with `{ httpOnly: true, secure: process.env.NODE_ENV === "production", sameSite: "strict", maxAge, path: "/" }`.
   - Client redirects to `/admin/dashboard.html`.
2. **Route Guarding (`lib/auth.js` + `server.js`):**
   - `getSession(req)` reads `req.cookies.smart_admin_session`, verifies JWT signature/expiry via `jwt.verify(token, JWT_SECRET)`.
   - **DB-backed token invalidation cutoff:** `getSession()` fetches `db.findOne("adminAuth", "credentials")`. If `credentials.updatedAt` and `payload.iatMs` exist, and `payload.iatMs < new Date(credentials.updatedAt).getTime()`, it returns `null` (invalidating all tokens issued before the password change).
   - `requireAuthPage` (mounted on `app.use("/admin", requireAuthPage)` before `express.static`): redirects to `/login.html` if `getSession(req)` is null.
   - `requireApiAuth`: returns `401 { error: "Not logged in." }` if `getSession(req)` is null.
   - Client-side (`admin/admin.js`): wraps `window.fetch` so any `401` response redirects to `/login.html`.
3. **Password Change (`POST /api/change-password`):**
   - Validates all 3 fields present, `newPassword === confirmPassword`, `newPassword.length >= 10` (`MIN_PASSWORD_LENGTH = 10`), `newPassword !== currentPassword`.
   - Verifies `currentPassword` against `getActivePasswordHash()`.
   - Hashes `newPassword` with `bcrypt.hashSync(newPassword, 12)` and upserts `{ id: "credentials", passwordHash, updatedAt }` in `adminAuth`.
   - Calls `clearSessionCookie(res)`. Client redirects to `/login.html?passwordChanged=1`.
4. **Logout (`POST /api/logout`):**
   - Calls `clearSessionCookie(res)` (`res.clearCookie("smart_admin_session", { path: "/" })`). Client redirects to `/index.html`.

#### Edge Cases
- If `ADMIN_EMAIL` or `JWT_SECRET` is missing, `misconfigured` is `true` and `verifyCredentials()` always returns `false` (logs warning on startup).
- If `db.findOne("adminAuth", "credentials")` throws inside `getSession()`, the `catch` block logs the error and allows the validly signed JWT session rather than locking the admin out.
- `scripts/hash-password.js` warns if password < 12 chars, while `lib/auth.js` enforces `MIN_PASSWORD_LENGTH = 10`.

#### Files Involved
`lib/auth.js`, `server.js`, `public/login.html`, `public/login-client.js`, `admin/admin.js`, `scripts/hash-password.js`.

---

### 2. Dashboard

#### Overview
Central overview page displaying 9 KPI stat cards, 3 recent-activity panels (up to 3 items each), and 8 quick-action shortcuts.

#### UI (`admin/dashboard.html` + `admin/dashboard.js`)
- **Stat Grid (`.stat-grid`, 9 `.stat-card`s):**
  1. `Students trained`: Hardcoded `2,000+` with trend badge `+2,000` (no API call).
  2. `Active services` (`#statServices`)
  3. `Gallery photos` (`#statGallery`)
  4. `Published notices` (`#statNotices`)
  5. `Open positions` (`#statCareers`)
  6. `New applications` (`#statApplications`) + `#statApplicationsBadge` (`<N> pending`, hidden when 0)
  7. `Contact inquiries` (`#statInquiries`, clickable → `inquiries.html`) + `#statInquiriesBadge` (`<N> new`, hidden when 0)
  8. `Active offers` (`#statOffers`)
  9. `Active popups` (`#statPopups`)
- **Recent Activity Panels (3 `.card`s, 3 items each):**
  - `Recent inquiries` (`#recentInquiriesBody`, link `View all` → `inquiries.html`)
  - `Recent notices` (`#recentNoticesBody`, link `View all` → `notices.html`)
  - `Recent applications` (`#recentApplicationsBody`, link `View all` → `applications.html`)
- **Quick Actions (`.quick-actions`, 8 links):**
  - `View inquiries` (`inquiries.html`), `Add a service` (`services.html`), `Upload a photo` (`gallery.html`), `Post a notice` (`notices.html`), `Post a job opening` (`careers.html`), `Review applications` (`applications.html`), `Create an offer flyer` (`offers.html`), `Configure site popups` (`popups.html`).

#### API Table
`loadDashboard()` in `admin/dashboard.js` calls 8 endpoints in parallel via `Promise.all` (all protected by `requireApiAuth`):
- `GET /api/services` (`server.js`)
- `GET /api/gallery` (`server.js` — note: public GET, no `requireApiAuth`)
- `GET /api/notices` (`server.js`)
- `GET /api/careers` (`server.js`)
- `GET /api/applications` (`server.js`)
- `GET /api/inquiries` (`server.js`)
- `GET /api/offers` (`server.js`)
- `GET /api/popups` (`server.js`)

Additionally, `admin/admin.js` calls `GET /api/inquiries/stats` on every admin page load to populate `#sidebarInquiryBadge`.

#### Data & Calculation (`admin/dashboard.js → loadDashboard()`)
- `statServices`: `services.filter(s => s.status === "active").length`
- `statGallery`: `gallery.length`
- `statNotices`: `notices.filter(n => n.status === "published").length`
- `statCareers`: `careers.filter(c => c.status === "open").length`
- `statApplications`: `applications.filter(a => !a.status || a.status === "pending").length`
- `statInquiries`: `inquiries.length` (total); `#statInquiriesBadge` & `#sidebarInquiryBadge` show `inquiries.filter(i => i.status === "unread").length`
- `statOffers`: `offers.filter(o => o.status === "active").length`
- `statPopups`: `popups.filter(p => isPopupActiveNow(p, now)).length` (client-side schedule check mirroring `server.js`)
- **Recent lists:**
  - Inquiries: sorted by `createdAt` descending, `.slice(0, 3)`
  - Notices: sorted by `date` descending, `.slice(0, 3)`
  - Applications: sorted by `createdAt` descending, `.slice(0, 3)`

#### Flow Steps
1. On page load, `loadDashboard()` executes `Promise.all` across the 8 `GET` endpoints.
2. Computes counts and updates DOM stat values, badges, and recent lists.
3. Updates only on page load/refresh (no WebSocket or polling).

#### Edge Cases
- Individual failed `fetch()` calls fall back to `[]` (`r.ok ? r.json() : []`).
- If `Promise.all` throws, all stat values reset to `"—"` and recent panels show `"Couldn't load recent ..."`.
- Charts: NOT FOUND IN CODEBASE.

#### Files Involved
`admin/dashboard.html`, `admin/dashboard.js`, `admin/admin.js`, `server.js`.

---

### 3. Inquiries

#### Overview
Receives contact form submissions from the public Contact page, stores them, optionally emails the admin, and lets the admin filter, search, view, update status (`unread` / `read` / `replied`), reply via external email/WhatsApp links, and delete inquiries.

#### UI (`admin/inquiries.html` + `admin/inquiries.js`)
- **Header:** `Inquiries`, `#inquiryCount` (`<total> total (<unread> unread) · Showing <filtered>`), `Refresh` button (`#refreshBtn`).
- **Toolbar:**
  - Status filter chips (`#inquiryChipRow`): `All` (`all`), `Unread` (`unread`), `Read` (`read`), `Replied` (`replied`).
  - Search input (`#inquirySearchInput`): placeholder `"Search by name, email, subject, phone..."`.
- **Table:** Columns `Sender` (name + email), `Phone` (`tel:` link), `Subject`, `Date Received`, `Status` (badge), `Actions` (`View`, Delete icon). Empty state `#inquiryEmptyState`: `"No inquiries found"`.
- **Detail Modal (`#inquiryDetailModalOverlay`):**
  - Header: `#modalInquirySubject`
  - Body (`#inquiryDetailBody`): `From`, `Received`, `Email` (`mailto:`), `Phone` (`tel:`), `Message Body` with `Copy Message` button (`#copyMsgBtn`).
  - Footer: Status dropdown (`#detailStatusSelect`: `Unread`, `Read`, `Replied`) + `Update` button (`#updateStatusBtn`), `Reply Email` (`#replyEmailBtn`, `mailto:` link), `💬 WhatsApp` (`#replyWhatsAppBtn`, `https://wa.me/...`, hidden if no phone), `Delete` (`#deleteInquiryBtn`).

#### API Table
| Method & Path | Auth | Request / Query | Response | Source |
| :--- | :--- | :--- | :--- | :--- |
| `POST /api/public/inquiries` | Public (`inquiryLimiter`: 20 / 15m / IP) | `{ name, email, phone, subject, message, contact_pref }` | `201 { ok: true, message, inquiryId }`; `200` if honeypot; `400` validation error | `server.js` |
| `GET /api/inquiries` | `requireApiAuth` | None | `200` Array of inquiry objects (newest first via `db.findAll`) | `server.js` |
| `GET /api/inquiries/stats` | `requireApiAuth` | None | `200 { total, unread, read, replied }` | `server.js` |
| `GET /api/inquiries/:id` | `requireApiAuth` | `:id` | `200` inquiry object; `404` | `server.js` |
| `PATCH /api/inquiries/:id/status` | `requireApiAuth` | `{ status }` (`"unread" \| "read" \| "replied"`) | `200` updated inquiry; `400`; `404` | `server.js` |
| `DELETE /api/inquiries/:id` | `requireApiAuth` | `:id` | `204` empty; `404` | `server.js` |

#### Data Schema (`inquiries` collection / `data/inquiries.json`)
| Field | Type | Required | Default / Validation | Source |
| :--- | :--- | :--- | :--- | :--- |
| `id` | string | Yes | `String(Date.now())` | `server.js` |
| `name` | string | Yes | Trimmed, max 100 chars | `server.js` |
| `email` | string | Yes | Trimmed, lowercased, regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, max 150 chars | `server.js` |
| `phone` | string \| null | No | Trimmed, max 40 chars, else `null` | `server.js` |
| `subject` | string | Yes | Trimmed, max 200 chars | `server.js` |
| `message` | string | Yes | Trimmed, max 4000 chars | `server.js` |
| `status` | string | Yes | `"unread"` (`"unread" \| "read" \| "replied"`) | `server.js` |
| `createdAt` | string (ISO) | Yes | `new Date().toISOString()` | `server.js` |
| `updatedAt` | string (ISO) | No | Set on status `PATCH` | `server.js` |
| `source` | string | Yes | `"Contact Page"` | `server.js` |

#### Flow Steps
1. **Public Submission (`public/Contact.html` + `public/script.js`):**
   - Visitor fills `#inquiryForm` (`#name`, `#email`, `#phone`, `#subject`, `#message`; hidden honeypot `#contact_pref`).
   - `script.js` validates required fields and email regex, `POST`s to `/api/public/inquiries`.
   - Server checks `contact_pref` honeypot: if non-empty, logs warning and returns `200 { ok: true, message: "Thank you for reaching out." }` without saving.
   - Server validates fields, inserts into `inquiries`, and calls `sendInquiryEmailNotification(newInquiry)` (uses `nodemailer` if `SMTP_USER` and `SMTP_PASS`/`GMAIL_APP_PASSWORD` are set; sends to `ADMIN_EMAIL` with `replyTo: inquiry.email`).
   - Client resets form and shows `#inquirySuccessPopup` (auto-closes after 6000ms).
2. **Admin View & Auto-Mark-Read:**
   - Opening a row calls `openInquiryModal(id)`. If `selectedInquiry.status === "unread"`, it automatically sends `PATCH /api/inquiries/:id/status` with `{ status: "read" }` (silently without toast).
3. **Reply & Status Update:**
   - Clicking `Reply Email` opens `mailto:` and triggers `updateInquiryStatus(id, "replied", false)`.
   - Clicking `💬 WhatsApp` (if phone exists; strips non-digits and prepends `977` for 10-digit numbers) opens `https://wa.me/...` and marks `"replied"`.
   - Manual status update uses `#detailStatusSelect` + `Update` button (`showToast`).
4. **Search & Filter:** Client-side filtering by status chip and case-insensitive substring match across `name`, `email`, `subject`, `phone`, `message`.
5. **Delete:** `confirm()` prompt → `DELETE /api/inquiries/:id` → removes from local array, closes modal, re-renders, updates `#sidebarInquiryBadge`.

#### Edge Cases
- Email notification failure is caught and logged; it does not fail the `POST /api/public/inquiries` request.
- Sorting controls, pagination, CSV/JSON export, and internal admin notes: NOT FOUND IN CODEBASE.

#### Files Involved
`public/Contact.html`, `public/script.js`, `admin/inquiries.html`, `admin/inquiries.js`, `admin/admin.js`, `server.js`.

---

### 4. Applications

#### Overview
Manages **Job Applications** submitted from the public Careers page (`Career.html`). (Admission/course applications: NOT FOUND IN CODEBASE.)

#### UI (`admin/applications.html` + `admin/applications.js`)
- **Header:** `Applications`, `#appCount` (`<total> application(s) · <pending> pending`), `Clean up rejected` button (opens `#cleanupModalOverlay`).
- **Toolbar:**
  - Status filter chips (`#appChipRow`): `All` (`all`), `Pending` (`pending`), `Reviewed` (`reviewed`), `Shortlisted` (`shortlisted`), `Rejected` (`rejected`).
  - Search input (`#appSearchInput`): placeholder `"Search applicant, position, email..."`.
- **Table:** Columns `Applicant` (name + `currentPosition`), `Position Applied`, `Contact & Exp` (email, phone, years exp), `CV / Resume` (`CV` download link or `No file`), `Status` (badge), `Applied Date`, actions (`View details`, `Delete`). Empty state `#appEmptyState`: `"No applications found"`.
- **Detail Modal (`#appDetailModalOverlay`):**
  - Displays `Applicant Name`, `Target Position`, `Email Address`, `Phone Number`, `Experience`, `Current Role`, `Qualification`, `Field of Study`, `Key Skills`, `Cover Letter / Note`, `Applied on`, and `Download <cvOriginalName>` button (`/api/applications/:id/cv`).
  - Footer: `#detailStatusSelect` (`Pending`, `Reviewed`, `Shortlisted`, `Rejected`), `Update` (`#updateDetailStatusBtn`), `Close`.
- **Cleanup Modal (`#cleanupModalOverlay`):**
  - Title: `Storage Hygiene — Clean Up Rejected`
  - Select `#cleanupDays`: `30 days`, `60 days`, `90 days`, `All rejected applications (regardless of age)` (`0`).
  - Button: `Clean up now` (`#confirmCleanupBtn`).

#### API Table
| Method & Path | Auth | Request / Query | Response | Source |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api/public/turnstile-sitekey` | Public | None | `200 { sitekey }` (falls back to `"1x00000000000000000000AA"`) | `server.js` |
| `POST /api/public/applications` | Public (`applicationLimiter`: 5 / 15m / IP) | `multipart/form-data` (`cvFile` + fields) | `201 { success: true, id, message }`; `200` if honeypot; `400`; `409` duplicate | `server.js` |
| `GET /api/applications` | `requireApiAuth` | None | `200` Array sorted by `createdAt` descending | `server.js` |
| `GET /api/applications/:id` | `requireApiAuth` | `:id` | `200` application object; `404` | `server.js` |
| `GET /api/applications/:id/cv` | `getSession(req)` | `:id` | `302` redirect (Blob URL) or `res.sendFile` (local); `401`/`302 /login.html`; `404` | `server.js` |
| `PUT /api/applications/:id/status` | `requireApiAuth` | `{ status }` (`"pending" \| "reviewed" \| "shortlisted" \| "rejected"`) | `200` updated application; `400`; `404` | `server.js` |
| `DELETE /api/applications/:id` | `requireApiAuth` | `:id` | `204` empty (also deletes CV file); `404` | `server.js` |
| `POST /api/applications/cleanup` | `requireApiAuth` | `{ days }` (integer >= 0, default `30`) | `200 { success: true, deletedCount, days }` | `server.js` |

#### Data Schema (`applications` collection / `data/applications.json`)
| Field | Type | Required | Default / Validation | Source |
| :--- | :--- | :--- | :--- | :--- |
| `id` | string | Yes | `"app" + Date.now()` | `server.js` |
| `fullName` | string | Yes | Max 150 chars | `server.js` |
| `email` | string | Yes | Trimmed, lowercased, max 150 chars | `server.js` |
| `phone` | string | Yes | Max 50 chars | `server.js` |
| `experience` | string | No | `""`, max 50 chars | `server.js` |
| `currentPosition` | string | No | `""`, max 150 chars | `server.js` |
| `education` | string | No | `""`, max 100 chars | `server.js` |
| `field` | string | No | `""`, max 150 chars | `server.js` |
| `skills` | string | No | `""`, max 500 chars | `server.js` |
| `coverLetter` | string | No | `""`, max 4000 chars | `server.js` |
| `jobTitle` | string | Conditional | Required unless `careerId` provided; max 150 chars | `server.js` |
| `careerId` | string | Conditional | Required unless `jobTitle` provided; max 100 chars | `server.js` |
| `cvUrl` | string | Yes | Saved via `blobStorage.saveUpload(buffer, "applications", filename)` | `server.js` |
| `cvOriginalName` | string | No | Original filename, max 200 chars | `server.js` |
| `status` | string | Yes | `"pending"` (`"pending" \| "reviewed" \| "shortlisted" \| "rejected"`) | `server.js` |
| `createdAt` | string (ISO) | Yes | `new Date().toISOString()` | `server.js` |

#### Flow Steps
1. **Public Submission (`public/Career.html` + `public/career.js`):**
   - `career.js` loads Turnstile sitekey from `GET /api/public/turnstile-sitekey` and renders widget in `#turnstile-container`.
   - Applicant uploads `cvFile` (PDF, DOC, or DOCX; max 4MB enforced by `multer` `cvMemoryUpload`).
   - Server checks honeypot `website` (returns `200` silently if filled), verifies Cloudflare Turnstile token via `https://challenges.cloudflare.com/turnstile/v0/siteverify` (skipped in non-production if `TURNSTILE_SECRET_KEY` is unset; fails closed in production), validates required fields + `req.file`.
   - Duplicate guard: rejects with `409` if same `email` and (`careerId` or `jobTitle`) was submitted within the last 24 hours.
   - Saves CV to `applications` folder (`cv-<timestamp>-<rand><ext>`) via `blobStorage.saveUpload()`.
2. **CV Access Control:**
   - Direct static access to `/img/applications` is blocked (`403 Forbidden`) by `BLOCKED_PATH_PREFIXES` in `server.js`.
   - Admin downloads CVs via `GET /api/applications/:id/cv`, which checks `getSession(req)` and either redirects to the Blob URL or calls `res.sendFile()`.
3. **Admin Management:**
   - Filter by status chip, search by `fullName`, `jobTitle`, `email`, `phone`, `field`.
   - Open detail modal → change status via `PUT /api/applications/:id/status`.
   - Delete single application (`DELETE /api/applications/:id`) or bulk-delete rejected applications older than `days` (`POST /api/applications/cleanup`), both of which also call `blobStorage.deleteUpload(cvUrl)`.

#### Edge Cases
- If `TURNSTILE_SECRET_KEY` is missing in `NODE_ENV === "production"`, `verifyTurnstileToken()` returns `false` and blocks all submissions.
- Pagination and export: NOT FOUND IN CODEBASE.

#### Files Involved
`public/Career.html`, `public/career.js`, `admin/applications.html`, `admin/applications.js`, `server.js`, `lib/blobStorage.js`.

---

### 5. Popup

#### Overview
Multi-record announcement/promo modal system supporting custom content or dynamic references to an existing Offer or Notice, with date/weekday/time scheduling, priority ordering, and per-visitor display frequency rules.

#### UI (`admin/popups.html` + `admin/popups.js`)
- **Header:** `Site Popups`, `#popupCount` (`<total> popup(s) · <active> active now`), `Add popup` button.
- **Toolbar:** Filter chips (`#popupChipRow`: `All`, `Active now`, `Scheduled`, `Expired`, `Disabled`), search input (`#popupSearchInput`).
- **Table:** Columns `Popup` (thumbnail/icon, internal name, content snippet), `Source` (`Custom`/`Offer`/`Notice` badge), `Schedule` summary, `Status` badge, `Actions` (`▲` / `▼` priority reorder, Edit, Delete).
- **Add/Edit Modal (`#popupModalOverlay`):**
  - `#popupName` (`Internal Name`, required, max 100)
  - `#popupEnabled` (`Enabled` toggle switch)
  - Source selector cards: `Custom` (`#srcOptCustom`), `Offer` (`#srcOptOffer` → `#popupOfferSelect` + `#offerPreviewCard`), `Notice` (`#srcOptNotice` → `#popupNoticeSelect` + `#noticePreviewCard`)
  - Custom fields (`#customSourceBlock`): `#popupTitle` (max 100), `#popupMessage` (max 500), `#file-popupPhoto` + `#popupPhotoUploadBtn` (note: UI hint says "up to 5MB", server `multer` enforces 4MB)
  - `#popupCtaLabel` (`Button Label`, max 40), `#popupCtaLink` (`Button Link (URL)`, max 500)
  - `#popupFrequency`: `Every page load` (`everyLoad`), `Once per visitor session` (`oncePerSession`), `Once per day` (`oncePerDay`)
  - Collapsible `Advanced: scheduling & days` (`#advancedSectionBox`): `#popupStartDate`, `#popupEndDate`, `#weekdayGroup` (`Sun`–`Sat`, `0`–`6`), `#popupStartTime`, `#popupEndTime`
  - Footer: `Cancel`, `Preview` (`#modalPreviewBtn` → opens `#mockPopupPreviewModal`), `Save popup` (`#popupSubmitBtn`).

#### API Table
| Method & Path | Auth | Request / Query | Response | Source |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api/public/site-popups` | Public | None | `200` Array of active, resolved popups sorted by `priority` asc | `server.js` |
| `GET /api/popups` | `requireApiAuth` | None | `200` All popups sorted by `priority` asc | `server.js` |
| `POST /api/popups` | `requireApiAuth` | Popup JSON | `201` created popup (`priority = maxPriority + 1`); `400` | `server.js` |
| `PUT /api/popups/:id` | `requireApiAuth` | Popup JSON | `200` updated popup; `400`; `404` | `server.js` |
| `POST /api/popups/:id/reorder` | `requireApiAuth` | `{ direction: "up" \| "down" }` | `200` sorted popups array; `400`; `404` | `server.js` |
| `POST /api/popups/:id/photo` | `requireApiAuth` | `multipart/form-data` (`photo`) | `200 { image, ...updated }`; `400`; `404` | `server.js` |
| `DELETE /api/popups/:id` | `requireApiAuth` | `:id` | `204` empty (deletes `existing.image`); `404` | `server.js` |

#### Data Schema (`popups` collection / `data/popups.json`)
| Field | Type | Required | Default / Validation | Source |
| :--- | :--- | :--- | :--- | :--- |
| `id` | string | Yes | `"pop" + Date.now()` | `server.js` |
| `name` | string | Yes | Required, trimmed, max 100 chars | `server.js` |
| `enabled` | boolean | No | `false` (server default; UI defaults checked for new) | `server.js` |
| `priority` | integer | Yes | `maxPriority + 1` on create; normalized `(i+1)*10` on reorder | `server.js` |
| `source` | string | Yes | `"custom"` (`"custom" \| "offer" \| "notice"`) | `server.js` |
| `refId` | string \| null | Conditional | Required if `source` is `"offer"` or `"notice"`; must exist in DB | `server.js` |
| `title` | string | No | `""`, max 100 chars | `server.js` |
| `message` | string | No | `""`, max 500 chars | `server.js` |
| `image` | string | No | `""` (URL from `/api/popups/:id/photo`) | `server.js` |
| `ctaLabel` | string | No | `"Learn more"`, max 40 chars | `server.js` |
| `ctaLink` | string | No | `""`, max 500 chars; normalized on public GET (`https://` prepended if no scheme/leading `/` or `#`) | `server.js` |
| `frequency` | string | Yes | `"everyLoad"` (`"everyLoad" \| "oncePerSession" \| "oncePerDay"`) | `server.js` |
| `schedule` | object | No | `{ startDate, endDate, daysOfWeek, startTime, endTime }` | `server.js` |
| `createdAt` | string (ISO) | Yes | `new Date().toISOString()` | `server.js` |
| `updatedAt` | string (ISO) | Yes | `new Date().toISOString()` | `server.js` |

#### Flow Steps
1. **Admin Save:** Submitting `#popupForm` sends `POST /api/popups` or `PUT /api/popups/:id`. If a new file is selected in `#file-popupPhoto`, `popups.js` then sends `POST /api/popups/:savedId/photo` with `FormData("photo", file)`.
2. **Server Filtering (`GET /api/public/site-popups`):**
   - `isPopupActiveNow(popup, now)` checks `enabled`, `startDate <= today <= endDate` (`YYYY-MM-DD`), `daysOfWeek` includes `now.getDay()`, and `startTime <= HH:MM <= endTime`.
   - Resolves `offer` (copies `title`, `description` → `message`, `image`, `tag`) or `notice` (copies `title`, `content` → `message`, `tag: "Notice"`). Skips if referenced record was deleted.
   - Sorts by `priority` ascending.
3. **Public Display (`public/index.html` + `public/popup.js`):**
   - On DOM ready, fetches `/api/public/site-popups`.
   - Filters queue via `shouldDisplayPopup(popup)` using key `"smart_popup_shown_" + popup.id`:
     - `oncePerSession`: checks `sessionStorage.getItem(key)`
     - `oncePerDay`: checks `Date.now() - parseInt(localStorage.getItem(key), 10) >= 86400000`
     - `everyLoad`: always `true`
   - Waits `800ms`, then calls `showNextPopup()` which populates `#sitePopupOverlay` and adds `.active`.
   - Closing via `#sitePopupClose`, `#sitePopupDismiss`, clicking `#sitePopupOverlay` backdrop, pressing `Escape`, or clicking `#sitePopupCta` records dismissal in `sessionStorage`/`localStorage` and, if more popups remain in `queue`, shows the next one after `400ms`.

#### Edge Cases
- UI label in `admin/popups.html` says `up to 5MB`, but `server.js` `memoryUpload` limit is `4 * 1024 * 1024` (4MB).
- Scheduling checks on `server.js` use server local `new Date()` (UTC on Vercel).

#### Files Involved
`admin/popups.html`, `admin/popups.js`, `public/index.html`, `public/popup.js`, `server.js`, `lib/blobStorage.js`.

---

### 6. Settings

#### Overview
Manages site-wide singleton settings (`id: "contact"`) for contact info, weekly business hours, featured holiday notice, footer content, and up to 10 custom social links (with auto-detected or custom-uploaded icons), plus CRUD for Service Categories and Career Divisions.

#### UI (`admin/settings.html` + `admin/settings.js`)
- **Card 1 — Contact info (`#settingsForm`):**
  - `Address` (`#settingsAddress`, textarea)
  - `Phone numbers` (`#settingsPhones`, textarea, one per line)
  - `Email` (`#settingsEmail`), `Working hours` (`#settingsHours`, textarea)
  - `WhatsApp link` (`#settingsWhatsapp`)
  - `Google Maps embed URL` (`#settingsMap`)
  - Note: `settings.js` checks for `#settingsMapDirections`, which is not present in `settings.html`.
  - `Weekly Business Hours (Timeshift)` (`#weeklyHoursGrid`): 7 rows (`monday`–`sunday`) with `.hour-open` (`type="time"`), `.hour-close` (`type="time"`), `.hour-closed` (`Closed` checkbox).
  - `Next Holiday Notice (Timeshift)` (`#settingsNextHoliday`, `<select>` populated from `/api/notices`).
  - Submit button: `Save contact info & hours` (`#settingsSaveBtn`).
- **Card 2 — Service categories:** `#categoryList` (inline `Rename` + `Remove` per item) + `#addCategoryForm` (`#newCategoryName`, `Add`).
- **Card 3 — Career divisions:** `#divisionList` (inline `Rename` + `Remove` per item) + `#addDivisionForm` (`#newDivisionName`, `Add`).
- **Card 4 — Footer content (`#footerContentForm`):**
  - `Tagline` (`#footerTagline`), `Copyright text` (`#footerCopyright`), `Footer note` (`#footerNote`)
  - `Social links` (`#socialLinksList`, max 10 rows with icon preview, label input, URL input, custom logo upload button, reset button, remove button) + `Add social link` (`#addSocialLinkBtn`)
  - `Footer CTA banner`: `#settingsFooterCtaText`, `#settingsFooterCtaLabel`, `#settingsFooterCtaLink`
  - Submit button: `Save footer content` (`#footerContentSaveBtn`).

#### API Table
| Method & Path | Auth | Request / Query | Response | Source |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api/public/settings` | Public | None | `200` merged `DEFAULT_SETTINGS` + DB doc + resolved `nextHoliday` | `server.js` |
| `GET /api/settings` | `requireApiAuth` | None | `200` merged `DEFAULT_SETTINGS` + DB doc | `server.js` |
| `PUT /api/settings` | `requireApiAuth` | Partial/full settings JSON | `200` updated settings doc; `400` validation error | `server.js` |
| `POST /api/settings/social-icon` | `requireApiAuth` | `multipart/form-data` (`photo`) | `200 { icon: iconUrl }`; `400` | `server.js` |
| `GET /api/categories` | `requireApiAuth` | None | `200` sorted `[{ id, name }]` | `server.js` |
| `POST /api/categories` | `requireApiAuth` | `{ name }` | `201` category; `400`; `409` duplicate | `server.js` |
| `PUT /api/categories/:id` | `requireApiAuth` | `{ name }` | `200` updated (cascades to `services`); `400`; `404`; `409` | `server.js` |
| `DELETE /api/categories/:id` | `requireApiAuth` | `:id` | `204`; `404` | `server.js` |
| `GET /api/career-categories` | `requireApiAuth` | None | `200` sorted `[{ id, name }]` | `server.js` |
| `POST /api/career-categories` | `requireApiAuth` | `{ name }` | `201` division; `400`; `409` duplicate | `server.js` |
| `PUT /api/career-categories/:id` | `requireApiAuth` | `{ name }` | `200` updated (cascades to `careers`); `400`; `404`; `409` | `server.js` |
| `DELETE /api/career-categories/:id` | `requireApiAuth` | `:id` | `204`; `404` | `server.js` |

#### Data Schema (`settings` singleton `id: "contact"` in `data/settings.json`)
Every setting key in `DEFAULT_SETTINGS` (`server.js`):
- `id`: `"contact"`
- `address`: string (max 300)
- `phones`: string[] (max 10 items; accepts array or newline-separated string)
- `email`: string (max 150)
- `hours`: string (max 200)
- `weeklyHours`: object with keys `sunday`, `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, each `{ open: "HH:MM", close: "HH:MM", closed: boolean }` (validated with `/^([01]\d|2[0-3]):[0-5]\d$/`, `open < close` when not closed)
- `nextHolidayNoticeId`: string \| null (validated against `notices` collection)
- `whatsapp`: string (max 300)
- `mapEmbedUrl`: string (max 1500)
- `mapDirectionsUrl`: string (max 500)
- `footerTagline`: string (max 200)
- `footerNote`: string (max 80)
- `footerCopyright`: string (max 200)
- `footerCtaText`: string (max 160)
- `footerCtaLabel`: string (max 40)
- `footerCtaLink`: string (max 300)
- `socialLinks`: `{ facebook, instagram, youtube, tiktok }` (each max 300; synced from `customSocialLinks` if not sent)
- `customSocialLinks`: array of `{ label (max 50), url (max 500), icon? (max 500) }`, max 10 items

#### Public Consumption
- **`public/script.js`:** Fetches `/api/public/settings` if `[data-contact]` or `.footer-social` exists on page.
  - `applyContactSettings(settings)`: updates `[data-contact]` elements (`IFRAME.src`, `A.href` for `whatsapp`/`email`/generic links, `phones` list, `data-contact-multiline` `<br>` formatting, `.footer-cta` visibility).
  - `applyFooterSocialLinks(settings)`: renders `.footer-social` icon links (custom uploaded icon, built-in SVG by platform regex, or Google/DuckDuckGo favicon fallback).
- **`public/timeshift.js`:** Fetches `/api/public/settings` on `Timeshift.html`, runs `renderTimeshift(settings.weeklyHours)` (live Open/Closed status + 7 day chips, refreshed every 60s) and `renderHolidayNotice(settings.nextHoliday)` (clickable holiday banner + detail modal).

#### Edge Cases
- Saving Contact info and Footer content are separate forms (`#settingsForm` and `#footerContentForm`), each sending partial `PUT /api/settings` payloads.
- Category/division name `"All"` (case-insensitive) is rejected with `400`.

#### Files Involved
`admin/settings.html`, `admin/settings.js`, `public/script.js`, `public/timeshift.js`, `server.js`, `lib/blobStorage.js`.

---

### 7. Other Admin Sections Present

1. **Services** (`admin/services.html`, `admin/services.js`): Manage institute courses/services (`name`, `category`, `duration`, `desc`, `enrolled`, `status`, `image`). Endpoints: `GET/POST /api/services`, `PUT/DELETE /api/services/:id`, `POST /api/services/:id/photo`, `GET /api/public/services`. (Legacy `admin/courses.html` redirects to `services.html`; `admin/courses.js` is unused.)
2. **Offers** (`admin/offers.html`, `admin/offers.js`): Manage promotional flyers (`title`, `description`, `tag`, `image`, `ctaLabel`, `ctaLink`, `status`). Used by Popups (`source: "offer"`). Endpoints: `GET/POST /api/offers`, `PUT/DELETE /api/offers/:id`, `POST /api/offers/:id/photo`, `GET /api/public/offers`.
3. **Careers** (`admin/careers.html`, `admin/careers.js`): Manage job openings (`title`, `category`, `location`, `employmentType`, `experience`, `description`, `status`, `image`) and divisions. Endpoints: `GET/POST /api/careers`, `PUT/DELETE /api/careers/:id`, `POST /api/careers/:id/photo`, `GET /api/public/careers`.
4. **Gallery** (`admin/gallery.html`, `admin/gallery.js`): Manage campus gallery photos (`title`, `desc`, `image`). Endpoints: `GET/POST /api/gallery`, `PUT/DELETE /api/gallery/:id`.
5. **Notices** (`admin/notices.html`, `admin/notices.js`): Manage student notices (`title`, `content`, `date`, `status`: `published`/`draft`). Used by Popups (`source: "notice"`) and Settings (`nextHolidayNoticeId`). Endpoints: `GET/POST /api/notices`, `PUT/DELETE /api/notices/:id`, `POST /api/notices/:id/toggle`, `GET /api/public/notices`.
6. **Testimonials** (`admin/testimonials.html`, `admin/testimonials.js`): Manage student testimonials (`name`, `text`, `service`, `photo`). Endpoints: `GET/POST /api/testimonials`, `PUT/DELETE /api/testimonials/:id`.
7. **About Us** (`admin/about.html`, `admin/about.js`): Manage singleton About page text, 5 fixed photo slots (`founderPhoto`, `storyPhoto`, `missionPhoto`, `visionPhoto`, `whyPhoto`), and dynamic `customSections`. Endpoints: `GET/PUT /api/about`, `POST /api/about/photo/:slot`, `GET/POST /api/about/sections`, `PUT/DELETE /api/about/sections/:id`, `POST /api/about/sections/:id/photo`, `GET /api/public/about`.

---

### 8. Cross-Cutting Architecture

#### Environment Variables (Names Only)
- **Auth:** `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH`, `JWT_SECRET`
- **Database (documented in `.env.example`, unused in `lib/db.js`):** `MONGODB_URI`
- **Storage:** `BLOB_READ_WRITE_TOKEN`
- **Email (`nodemailer`):** `SMTP_USER`, `SMTP_PASS`, `GMAIL_APP_PASSWORD`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`
- **CAPTCHA:** `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`
- **Runtime:** `PORT`, `NODE_ENV`

#### Database Layer (`lib/db.js`)
- Despite comments in `server.js`, `lib/auth.js`, and `.env.example` mentioning MongoDB Atlas, `lib/db.js` currently implements **only local JSON file storage** (`data/<collectionName>.json`). There is no `mongodb` driver in `package.json` and no MongoDB connection code in `lib/db.js`.
- Exports `findAll`, `findOne`, `insertOne`, `updateOne`, `deleteOne`.
- Uses an in-memory per-collection promise queue (`withLock`) to serialize writes and writes to `<file>.<pid>.tmp` before `fs.renameSync` (with a `writeFileSync` fallback on Windows).

#### File Storage Layer (`lib/blobStorage.js`)
- Checks `const useBlob = !!process.env.BLOB_READ_WRITE_TOKEN`.
- **When `useBlob` is true:** Dynamically `require("@vercel/blob")` (note: `@vercel/blob` is not listed in `package.json`) and calls `put(`${folder}/${filename}`, buffer, { access: "public", addRandomSuffix: false })`, returning `blob.url`. `deleteUpload()` calls `del(storedPath)` if URL contains `.public.blob.vercel-storage.com`.
- **When `useBlob` is false:** Writes buffer to `public/img/<folder>/<filename>` (or `img/<folder>/<filename>`) and returns `/img/<folder>/<filename>`. `deleteUpload()` restricts deletion to `ALLOWED_FOLDERS` (`gallery`, `testimonials`, `about`, `careers`, `services`, `offers`, `applications`, `popup`, `popups`, `about-sections`, `social-icons`).
- `server.js` uses `multer.memoryStorage()` (4MB limit) for both photos (`ALLOWED_IMAGE_TYPES`: jpg/png/webp/gif) and CVs (`ALLOWED_CV_TYPES`: pdf/doc/docx).

#### Middleware List & Order (`server.js`)
1. `app.set("trust proxy", 1)`
2. `helmet({ contentSecurityPolicy: false })` (CSP disabled due to inline `onclick="..."` handlers)
3. `cookieParser()`
4. `express.json({ limit: "1mb" })`
5. Custom `BLOCKED_PATH_PREFIXES` guard returning `403 Forbidden` for `/data`, `/lib`, `/scripts`, `/server.js`, `/package.json`, `/.env`, `/.git`, `/docs`, `/img/applications`, etc.
6. `app.use("/admin", requireAuthPage)` + `app.get("/admin", ...)` redirect to `/admin/dashboard.html`
7. `express.static(publicDir)` (if `public/` exists)
8. `express.static(__dirname)`
9. Route-specific middleware: `loginLimiter`, `changePasswordLimiter`, `applicationLimiter`, `inquiryLimiter`, `requireApiAuth`, `handlePhotoUpload`, `handleCvUpload`
10. Centralized error handler (`(err, req, res, next)`) returning `503` for `MongoServerSelectionError`/`MongoNetworkError` or `500` generic error.

#### Deployment Constraints
- `server.js` exports `app` and only calls `app.listen(PORT)` when `require.main === module` (Vercel serverless compatibility).
- Vercel's filesystem is read-only/ephemeral: without a real DB adapter (currently `lib/db.js` is JSON-only) and `@vercel/blob` installed + `BLOB_READ_WRITE_TOKEN` set, writes to `data/*.json` and `public/img/*` will not persist in serverless production.

---

## C. Rebuild Checklist

1. **Dependencies (`package.json`):** Install `express`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, `helmet`, `express-rate-limit`, `multer`, `nodemailer`, `dotenv` (plus `@vercel/blob` and a DB driver such as `mongodb` if deploying to serverless).
2. **Environment Variables:** Configure `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH` (via `scripts/hash-password.js`), `JWT_SECRET`, `BLOB_READ_WRITE_TOKEN`, `SMTP_*` (optional), `TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY`, `NODE_ENV`.
3. **Core `lib/` Modules:** Implement `lib/db.js` (`findAll`, `findOne`, `insertOne`, `updateOne`, `deleteOne`), `lib/blobStorage.js` (`saveUpload`, `deleteUpload`), and `lib/auth.js` (`verifyCredentials`, `changePassword`, `createSessionCookie`, `clearSessionCookie`, `getSession`, `requireAuthPage`, `requireApiAuth`).
4. **Collections:** `adminAuth`, `settings`, `popups`, `inquiries`, `applications`, `notices`, `offers`, `services`, `categories`, `careers`, `careerCategories`, `gallery`, `testimonials`, `about`.
5. **Express Middleware & Routes (`server.js`):** Set up `trust proxy`, `helmet`, `cookieParser`, `express.json`, blocked-path guard, `/admin` page auth guard, static serving, auth routes, settings/popups/inquiries/applications/content routes, and error handler.
6. **Admin Frontend (`admin/`):** `admin.css`, `admin.js`, `dashboard.html/.js`, `inquiries.html/.js`, `applications.html/.js`, `popups.html/.js`, `settings.html/.js`, plus content pages (`services`, `offers`, `careers`, `gallery`, `notices`, `testimonials`, `about`).
7. **Public Integration (`public/`):** `login.html/.js`, `Contact.html` + `script.js`, `Career.html` + `career.js`, `index.html` + `popup.js`, `Timeshift.html` + `timeshift.js`.

---

## D. "NOT FOUND IN CODEBASE" List

- MongoDB connection/driver implementation inside `lib/db.js` (and `mongodb` package in `package.json`)
- `@vercel/blob` in `package.json` dependencies (referenced dynamically in `lib/blobStorage.js`)
- `vercel.json` configuration file
- Separate `models/` or schema files
- Dashboard charts or real-time polling/WebSockets
- Inquiries: sorting controls, pagination, CSV/JSON export, internal admin notes, in-app email reply composer
- Applications: admission/course applications, pagination, export
- Forgot password / password reset flow (link on `public/login.html` is `href="#"`)
- `#settingsMapDirections` input in `admin/settings.html` (referenced defensively by `admin/settings.js`)

---

## E. Open Questions

1. **Production DB:** `lib/db.js` only implements local JSON storage, yet `.env.example`, `lib/auth.js` comments, and `server.js` error handling reference MongoDB. Is MongoDB planned or removed?
2. **`@vercel/blob` dependency:** `lib/blobStorage.js` requires `@vercel/blob` when `BLOB_READ_WRITE_TOKEN` is set, but it is missing from `package.json`. Should it be added before deploying?
3. **Popup upload size:** `admin/popups.html` tells users `up to 5MB`, while `server.js` limits `multer` photo uploads to `4MB`. Which limit is intended?
4. **Timezone for popup scheduling:** `isPopupActiveNow()` uses the server's local `Date()` (UTC on Vercel, NPT locally). Should scheduling use a fixed institute timezone (e.g., `Asia/Kathmandu`)?

---

## Verification Table (API Routes)

| Method & Path | File & Location |
| :--- | :--- |
| `GET /admin` | `server.js:117` |
| `POST /api/login` | `server.js:142-163` |
| `POST /api/logout` | `server.js:165-168` |
| `POST /api/change-password` | `server.js:180-205` |
| `GET /api/public/settings` | `server.js:279-302` |
| `GET /api/settings` | `server.js:304-310` |
| `PUT /api/settings` | `server.js:312-447` |
| `POST /api/settings/social-icon` | `server.js:2134-2146` |
| `GET /api/public/site-popups` | `server.js:646-713` |
| `GET /api/popups` | `server.js:715-723` |
| `POST /api/popups` | `server.js:725-751` |
| `POST /api/popups/:id/reorder` | `server.js:753-798` |
| `PUT /api/popups/:id` | `server.js:800-820` |
| `DELETE /api/popups/:id` | `server.js:822-836` |
| `POST /api/popups/:id/photo` | `server.js:838-862` |
| `GET /api/public/about` | `server.js:914-919` |
| `GET /api/about` | `server.js:921-927` |
| `PUT /api/about` | `server.js:929-966` |
| `POST /api/about/photo/:slot` | `server.js:972-995` |
| `GET /api/about/sections` | `server.js:1003-1010` |
| `POST /api/about/sections` | `server.js:1012-1047` |
| `PUT /api/about/sections/:id` | `server.js:1049-1081` |
| `DELETE /api/about/sections/:id` | `server.js:1083-1103` |
| `POST /api/about/sections/:id/photo` | `server.js:1105-1134` |
| `GET /api/public/categories` | `server.js:1168-1174` |
| `GET /api/categories` | `server.js:1176-1182` |
| `POST /api/categories` | `server.js:1184-1203` |
| `PUT /api/categories/:id` | `server.js:1205-1240` |
| `DELETE /api/categories/:id` | `server.js:1242-1251` |
| `GET /api/public/notices` | `server.js:1265-1271` |
| `GET /api/notices` | `server.js:1273-1279` |
| `POST /api/notices` | `server.js:1281-1301` |
| `PUT /api/notices/:id` | `server.js:1303-1318` |
| `POST /api/notices/:id/toggle` | `server.js:1320-1332` |
| `DELETE /api/notices/:id` | `server.js:1334-1342` |
| `GET /api/public/services` | `server.js:1353-1359` |
| `GET /api/services` | `server.js:1361-1367` |
| `POST /api/services` | `server.js:1369-1392` |
| `PUT /api/services/:id` | `server.js:1394-1414` |
| `DELETE /api/services/:id` | `server.js:1416-1428` |
| `POST /api/services/:id/photo` | `server.js:1430-1451` |
| `GET /api/public/offers` | `server.js:1459-1467` |
| `GET /api/offers` | `server.js:1469-1477` |
| `POST /api/offers` | `server.js:1479-1503` |
| `PUT /api/offers/:id` | `server.js:1505-1523` |
| `DELETE /api/offers/:id` | `server.js:1525-1537` |
| `POST /api/offers/:id/photo` | `server.js:1539-1560` |
| `GET /api/public/career-categories` | `server.js:1584-1590` |
| `GET /api/career-categories` | `server.js:1592-1598` |
| `POST /api/career-categories` | `server.js:1600-1619` |
| `PUT /api/career-categories/:id` | `server.js:1621-1656` |
| `DELETE /api/career-categories/:id` | `server.js:1658-1668` |
| `GET /api/public/careers` | `server.js:1677-1683` |
| `GET /api/careers` | `server.js:1685-1691` |
| `POST /api/careers` | `server.js:1693-1729` |
| `PUT /api/careers/:id` | `server.js:1731-1763` |
| `DELETE /api/careers/:id` | `server.js:1765-1777` |
| `POST /api/careers/:id/photo` | `server.js:1779-1800` |
| `GET /api/public/turnstile-sitekey` | `server.js:1875-1877` |
| `POST /api/public/applications` | `server.js:1879-1978` |
| `GET /api/applications` | `server.js:1980-1988` |
| `GET /api/applications/:id` | `server.js:1990-1998` |
| `GET /api/applications/:id/cv` | `server.js:2000-2030` |
| `PUT /api/applications/:id/status` | `server.js:2032-2046` |
| `DELETE /api/applications/:id` | `server.js:2048-2060` |
| `POST /api/applications/cleanup` | `server.js:2062-2086` |
| `GET /api/gallery` | `server.js:2154-2159` |
| `POST /api/gallery` | `server.js:2161-2187` |
| `PUT /api/gallery/:id` | `server.js:2189-2211` |
| `DELETE /api/gallery/:id` | `server.js:2213-2224` |
| `GET /api/testimonials` | `server.js:2231-2236` |
| `POST /api/testimonials` | `server.js:2238-2265` |
| `PUT /api/testimonials/:id` | `server.js:2267-2290` |
| `DELETE /api/testimonials/:id` | `server.js:2292-2303` |
| `POST /api/public/inquiries` | `server.js:2386-2448` |
| `GET /api/inquiries` | `server.js:2451-2458` |
| `GET /api/inquiries/stats` | `server.js:2461-2472` |
| `GET /api/inquiries/:id` | `server.js:2475-2483` |
| `PATCH /api/inquiries/:id/status` | `server.js:2486-2505` |
| `DELETE /api/inquiries/:id` | `server.js:2508-2518` |
