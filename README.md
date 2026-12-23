# TALARI CHINNA — Premium 3D AI Developer Portfolio

> **Building Intelligent Digital Experiences.**

Full-stack, interactive 3D black-and-gold developer portfolio for **Talari Chinna** (`B.Tech CSE (AI & ML)`, VEMU Institute of Technology, Class of 2028), built with **React 18 + Vite + Tailwind v4 + Three.js / React Three Fiber + Framer Motion + Express + Supabase Postgres/Auth/Storage + Google Gemini API**.

---

## Key Features

1. **Premium Black & Gold 3D Design** — Sculpted Three.js neural centerpiece, mouse-responsive parallax, 3D Universe Navigation, animated preloader, glassmorphism surfaces, reduced-motion support, custom 404 page, and hidden Easter Eggs (Konami code, 5x brand mark click, `sudo talari` in terminal).
2. **Personal AI Portfolio Assistant (Gemini API)** — Floating across the entire site with modes (`General`, `Recruiter`, `Developer`, `Certificate`, `Project Guide`, `Voice Assistant`, `Contact`), **English & Telugu**, Web Speech API voice input/output, persisted history, suggested questions, typing animations, and strict database grounding.
3. **Advanced 3D Project Laboratory** — Interactive 3D tilt cards for *Smart Face Recognition Attendance System*, *CampusSync AI*, and *ACADVAULT AI*; side-by-side **Project Comparison**; full presentation modal with architecture flow diagram, core modules, screenshots/video gallery, and scoped **AI Project Explainer**.
4. **Advanced Certificate Showcase** — 3D cards, category/search/featured filters, full-screen image/PDF preview modal, dynamic QR codes via `qrcode`, and strict verification badges shown **only** when an authentic `verification_url` is configured.
5. **Interactive AI Lab & Developer Tools** — **AI Resume Analyzer** (explicit consent + in-memory zero-retention processing), **Smart Project Recommender**, **AI Recruiter Summary**, **Sandboxed Coding Playground** (real sandboxed JS execution + Gemini trace/explain/improve for Java/Python), **Developer Terminal** (`Ctrl+K`), **Recruiter Mode Drawer**, and **Live GitHub Integration** (`@Talari-Chinna2`).
6. **Secure Admin Dashboard (`/admin`)** — Protected by Supabase Auth + server-side `app_metadata.role === 'admin'` JWT verification + Postgres RLS on every table. Manage profile, resume PDF, education, skills, projects, media uploads, certificates, achievements, timeline, chatbot knowledge, theme/AI toggles, contact inbox, and visitor analytics charts.

---

## Dedicated Supabase Project

- **Project name:** `talari-chinna-portfolio` (separate from `Acadvault`, which was left untouched)
- **Project ref:** `odcuvjqxzczgdvcfoegm`
- **Schema & RLS:** [`supabase/schema.sql`](supabase/schema.sql)
- **Seed data:** [`supabase/seed.sql`](supabase/seed.sql)

Every table in `public` has Row Level Security (RLS) enabled with zero Supabase Security Advisor warnings.

---

## Setup Instructions

### 1. Install dependencies
```bash
npm install
```

### 2. Configure `.env`
Copy `.env.example` to `.env` (already pre-populated with your public Supabase URL & publishable key) and add:
- **`GEMINI_API_KEY`** — required for the AI Portfolio Assistant, Resume Analyzer, Recruiter Summary, Project Recommender, and Code Explainer. (Never prefix with `VITE_`!)
- **`GEMINI_MODEL`** — defaults to `gemini-3.8-flash`.
- **`GITHUB_TOKEN`** *(optional)* — raises GitHub public API rate limits on the server.

### 3. Create your Admin Account
1. Open your Supabase Dashboard for **`talari-chinna-portfolio`** → **Authentication → Users → Add user**.
2. Create an account with your email and a strong password.
3. Grant admin access safely via `raw_app_meta_data` (run in Supabase SQL Editor):
   ```sql
   update auth.users
   set raw_app_meta_data = coalesce(raw_app_meta_data, '{}'::jsonb) || '{"role":"admin"}'::jsonb
   where email = 'YOUR_ADMIN_EMAIL@example.com';
   ```
4. Sign in at `/admin` to edit every section, upload your PDF resume, add authentic certificates with verification URLs, and manage inquiries.

### 4. Run locally
```bash
npm run dev
```
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3001`

### 5. Production Build & Start
```bash
npm run build
npm start
```
In production, Express serves both `/api/*` and the compiled `dist/` frontend on `PORT` (default `3001`).

---

## Security Highlights
- `GEMINI_API_KEY` stays strictly server-side; never exposed in Vite frontend bundles.
- Admin routes verify Supabase JWTs server-side and check `app_metadata.role === 'admin'` (never user-editable `user_metadata`).
- Every write runs through the user's authenticated Supabase token so Postgres RLS is enforced as a second defense layer.
- AI Resume Analyzer enforces explicit consent, uses `multer.memoryStorage()`, and zeros out the uploaded buffer immediately after analysis.
- Zero fabricated certificates, awards, internships, proficiency scores, or GitHub contribution stats.
