# ShifaCare Family Clinic — AI Booking Assistant

A full-stack AI-assisted clinic appointment booking and management portal built for **Family Clinic**. Patients can book, reschedule, or cancel 30-minute appointments using plain **English or Roman Urdu**, while doctors and reception staff manage schedules through dedicated role-based dashboards.

> **Disclaimer:** This is a fictional **hackathon MVP / demo project**. It does not handle real patient records and is not intended for production healthcare use.

---

## Features 
https://github.com/Khadeejahchd/ShifaCare-Clinic-Assistant

- **AI Scheduling Assistant (English & Roman Urdu)** — Uses Groq LLM intent extraction (`openai/gpt-oss-120b` with fallback to `openai/gpt-oss-20b`) to understand requests like *"kal Dr. Nadia ke saath slot hai?"* or *"book me Friday at 4"*, while deterministic backend logic validates slots, enforces clinic rules, and requires explicit confirmation before modifying appointments.
- **Zero Double-Booking** — Enforced at the database level with a partial unique index on `(doctor_id, date, time) WHERE status = 'BOOKED'`.
- **Safety & Privacy Guardrails** — Detects emergency keywords (chest pain, breathing issues, unconsciousness), refuses requests for medical diagnosis/prescriptions, and prevents patients from viewing other patients' data.
- **Role-Based Portals**
  - **Patient (`/patient`)** — Chat assistant with streaming status updates, quick slot selection, booking/reschedule/cancel confirmations, and appointment history.
  - **Doctor (`/doctor`)** — Doctor-specific schedule and appointment view.
  - **Reception (`/reception`)** — Clinic-wide appointment management and one-click demo data reset (`POST /api/reset`).
- **Secure Cookie Auth** — Email/password login verified with `bcryptjs` and signed HS256 JWT sessions (`jose`) stored in the `shifacare_session` cookie.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack), React 19, TypeScript
- **Styling:** Tailwind CSS v4, `lucide-react`
- **Database:** Neon Serverless PostgreSQL (`@neondatabase/serverless`)
- **AI:** Groq OpenAI-compatible API (`openai` SDK → `https://api.groq.com/openai/v1`)
- **Auth:** `jose` (JWT) + `bcryptjs`

---

## Seeded Doctors & Clinic Hours

Clinic timezone: `Asia/Karachi` · Slot duration: **30 minutes** · Closed **Saturday & Sunday**

| Doctor | Specialty | Working Days | Hours |
| --- | --- | --- | --- |
| Dr. Nadia Rehman | General Physician | Mon – Fri | 10:00 – 13:00 |
| Dr. Kashif Mir | Dentist | Mon, Wed, Fri | 15:00 – 18:00 |
| Dr. Amna Farooq | Paediatrician | Tue, Thu | 11:00 – 14:00 |

---

## Demo Accounts

All accounts are fictional (`@shifacare.example`) and seeded with the demo password **`Demo123!`**:

| Role | Name | Email |
| --- | --- | --- |
| Patient | Bilal Hassan | `bilal@shifacare.example` |
| Patient | Usama Tariq | `usama@shifacare.example` |
| Patient | Rabia Anwar | `rabia@shifacare.example` |
| Patient | Hira Siddiqui | `hira@shifacare.example` |
| Reception | Reception Desk | `reception@shifacare.example` |
| Doctor | Dr. Nadia Rehman | `nadia@shifacare.example` |
| Doctor | Dr. Kashif Mir | `kashif@shifacare.example` |
| Doctor | Dr. Amna Farooq | `amna@shifacare.example` |

> **Security note:** Never reuse `Demo123!` in production. Before deploying for real users, change the seed password logic in `lib/seed-data.ts` to read from an environment variable and remove the one-click demo credential buttons from `components/LoginClient.tsx`.

---

## Getting Started

### 1. Prerequisites

- Node.js 20+ (Node 22 recommended)
- A [Neon](https://neon.tech/) PostgreSQL database
- A [Groq](https://console.groq.com/) API key

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the project root (this file is gitignored — **never commit it**):

```env
DATABASE_URL=postgresql://<user>:<password>@<host>/<db>?sslmode=require
GROQ_API_KEY=gsk_your_groq_api_key
SESSION_SECRET=replace-with-a-random-string-at-least-16-chars
CLINIC_TODAY=2026-12-15
```

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | Neon PostgreSQL connection string |
| `GROQ_API_KEY` | Groq API key for AI intent extraction |
| `SESSION_SECRET` | Secret used to sign JWT session cookies (minimum 16 characters) |
| `CLINIC_TODAY` | Optional fixed clinic date (`YYYY-MM-DD`) for demos/testing; defaults to `2026-12-15` |

### 4. Seed the Database

Creates tables, partial unique index, doctors, demo users, and 3 sample appointments:

```bash
npm run seed
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. Unauthenticated users are redirected to `/login`.

---

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js dev server |
| `npm run build` | Build production bundle |
| `npm start` | Start production server |
| `npm run lint` | Run Next.js linting |
| `npm run seed` | Create schema and seed demo data |

---

## Testing

Unit tests for slot calculation, date formatting, and time normalization:

```bash
npx tsx --test tests/slots.test.ts
```

End-to-end acceptance tests (requires the app running and seeded; defaults to `http://127.0.0.1:3006`):

```bash
# Set E2E_BASE_URL if running on http://localhost:3000
E2E_BASE_URL=http://localhost:3000 npx tsx tests/e2e.ts
```

On Windows PowerShell:

```powershell
$env:E2E_BASE_URL="http://localhost:3000"
npx tsx tests/e2e.ts
```

---

## Project Structure

```text
app/
  api/
    appointments/       # GET appointments (role-scoped)
    auth/login/         # POST login (bcrypt + JWT cookie)
    auth/logout/        # POST logout
    auth/me/            # GET current session user
    availability/       # GET doctor slot availability
    chat/               # GET history, POST AI booking chat
    confirm/            # POST confirm/reject pending booking action
    reset/              # POST reset demo data (reception only)
  doctor/               # Doctor dashboard page
  login/                # Sign-in page with demo account selector
  patient/              # Patient AI assistant & appointments page
  reception/            # Reception dashboard page
components/             # Client UI components (AppShell, Login, Patient, Doctor, Reception)
lib/
  ai.ts                 # Groq intent extraction & time normalization
  auth.ts               # JWT creation/verification & session helpers
  clinic.ts             # Clinic date/time constants and formatting
  confirm.ts            # Pending action confirmation handler
  db.ts                 # Neon SQL client helper
  seed-data.ts          # Schema DDL, seed users/doctors/appointments, reset logic
  slots.ts              # Deterministic slot generation & validation rules
scripts/
  seed.ts               # CLI database seed script
tests/
  slots.test.ts         # Unit tests
  e2e.ts                # End-to-end API tests
shifacare/              # Separate legacy v3.0 app (React + Vite + Express + Supabase)
```

---

## Note on the `shifacare/` Directory

The `shifacare/` subdirectory holds a separate earlier v3.0 implementation (React + Vite + Express + Supabase) with its own `README.md`, `package.json`, and SQL migrations. It is not used by the root Next.js application.
