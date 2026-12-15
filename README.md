# MediteraSec

Website for **MediteraSec** and its product **Pulse**, a hybrid intrusion detection and prevention system for small and medium businesses. Live at **[mediterasec.vercel.app](https://mediterasec.vercel.app)**.

![Pulse dashboard preview](public/dashboard-preview.png)

This repository contains only the public website. The Pulse detection engine and backend are developed separately and are not part of it.

## About Pulse

Pulse was built as a capstone project with WeMake3D (Tunis). It watches network traffic and hosts at the same time:

- two-stage NIDS/HIDS architecture, with events transported over MQTT
- stacked ensemble (Random Forest, XGBoost and TabNet, combined by a LightGBM meta-learner)
- multi-tenant NestJS/PostgreSQL backend with row-level security
- Next.js dashboard with live alerts, GeoIP enrichment and AlienVault OTX threat intelligence

## The site

- Next.js (App Router), React, TypeScript, Tailwind CSS
- English and French (`src/dictionaries/`), with the locale chosen from the browser's `Accept-Language` header (`src/middleware.ts`)
- Pages: home, Pulse, about, partnership, contact, terms, privacy
- Early-access waitlist and contact form stored in Supabase. The contact form also sends an email notification via SMTP (Nodemailer).
- Sitemap, robots and JSON-LD structured data for search engines

```
src/app/[lang]/     localized pages
src/app/api/        contact and waitlist endpoints
src/components/     navbar, footer, language toggle
src/dictionaries/   en.json, fr.json
```

## Running locally

```bash
npm install
npm run dev        # http://localhost:3000
```

Create `.env.local` with:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SMTP_HOST=
SMTP_PORT=
SMTP_SECURE=
SMTP_USER=
SMTP_PASS=
```

The pages render without these variables. Only the waitlist and contact forms need them.
