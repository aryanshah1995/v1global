# V1 Global — Corporate Website

**"One Partner. Every Business Possibility."**  
*People. Technology. Growth.*

A modern, enterprise-grade corporate website built with **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS v4**, **Framer Motion**, **Lucide Icons**, and **Zod** validation.

---

## Key Features

- **Full Multi-Page Architecture**
  - `/` — Homepage (Hero, Company Intro, All 8 Service Practices, Why Choose V1 Global, Interactive 10-Industry Explorer, 6 Engagement Models, 5-Stage Process, Editorial Practice Highlights, FAQ Accordion, Conversion CTA)
  - `/about` — Who We Are, Mission, Vision, Approach, Quality, Long-Term Relationships, editable placeholders
  - `/services` — Complete service directory with jump navigation and all 64 capabilities
  - `/services/[slug]` — 8 dedicated, SEO-optimized service landing pages with benefits, deliverables, related industries, and pre-populated Service Enquiry Form
  - `/industries` — All 10 industries with challenges, solutions, deliverables, and linked capabilities
  - `/our-approach` — 5-stage delivery process, 6 engagement models, comparison matrix, governance standards
  - `/careers` — Capability tracks and working Talent Network submission form
  - `/contact` — Tabbed Consultation / Proposal / General Enquiry form, WhatsApp/Email links, Calendly embed/placeholder, editable business hours & locations
  - `/privacy` & `/terms` — Editable legal templates
- **Working Server-Side Form Backends**
  - `POST /api/enquiries` — Validates all 9 required fields with Zod, checks honeypot & rate limits, writes atomically to `data/enquiries.json`, optionally forwards JSON to `ENQUIRY_WEBHOOK_URL`, and returns a real HTTP 201 with a generated Reference ID (e.g. `V1G-2026-A3F1`).
  - `POST /api/newsletter` — Duplicate-aware subscription storage in `data/newsletter.json`.
  - `POST /api/careers` — Talent network submissions stored in `data/careers.json`.
- **Technical SEO**
  - Unique page titles, meta descriptions, keywords, Open Graph metadata
  - Dynamic `/sitemap.xml` (`src/app/sitemap.ts`)
  - Dynamic `/robots.txt` (`src/app/robots.ts`)

---

## Running Locally

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`.

### Production Build

```bash
npm run build
npm start
```

---

## Environment Variables (`.env.local`)

See `.env.example` for full documentation:

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Canonical production URL used for sitemap, robots.txt, and Open Graph metadata |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Public business enquiry email |
| `NEXT_PUBLIC_CONTACT_PHONE` | Public contact telephone number |
| `NEXT_PUBLIC_WHATSAPP_NUMBER` | Digits-only WhatsApp number with country code (e.g. `15551234567`) |
| `NEXT_PUBLIC_WHATSAPP_DEFAULT_MESSAGE` | Prefilled WhatsApp message |
| `NEXT_PUBLIC_CALENDLY_URL` | Full Calendly URL (e.g. `https://calendly.com/your-team/discovery-call`) to enable the embedded scheduler |
| `ENQUIRY_WEBHOOK_URL` | Optional server-side webhook (Zapier, Make, n8n, HubSpot, Slack, internal CRM) receiving validated JSON payloads |
| `ENQUIRY_WEBHOOK_SECRET` | Optional shared secret sent in `X-V1Global-Signature` header |
| `DATA_STORAGE_DIR` | Optional custom directory for JSON submission persistence (defaults to `./data`) |

---

## How to Edit Content

All business content is cleanly separated from UI components for easy expansion:

- **Brand, contact details, hours, locations, nav links:** `src/config/site.ts`
- **Services (add new categories or sub-services):** `src/data/services.ts`
- **Industries:** `src/data/industries.ts`
- **Engagement models, process steps, FAQs, budget ranges, career tracks:** `src/data/company.ts`
- **Design tokens (palette, fonts):** `src/app/globals.css`
- **Corporate photography:** `public/images/`

---

## Deployment Notes

- **Self-hosted Node.js / VPS / Docker:** Run `npm run build && npm start` with a persistent disk volume for `./data` (or configure `DATA_STORAGE_DIR`).
- **Serverless platforms (e.g. Vercel):** Serverless filesystems are ephemeral — configure `ENQUIRY_WEBHOOK_URL` or swap `src/lib/storage.ts` for a managed database (PostgreSQL, Supabase, MongoDB, etc.) and/or transactional email provider (Resend, SendGrid, AWS SES).
- **Pre-launch checklist:** Replace placeholder text in `src/config/site.ts`, `src/app/about/page.tsx`, `src/app/privacy/page.tsx`, and `src/app/terms/page.tsx` with verified legal and contact details.
