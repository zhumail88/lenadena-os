# LendenOS — Strategic Roadmap

> **Architecture:** Single-tenant deployment model. Each business gets an isolated environment for maximum data privacy and performance.

---

## Phase 1 — Financial Core & Auth (Weeks 1-2)
**Goal:** Establish the ledger and security foundations.

- [ ] **Supabase Foundation:** Initialize PostgreSQL schema with `businesses`, `profiles`, `ledgers`, and `transactions`.
- [ ] **RLS Implementation:** Configure strict "Owner-Only" access policies for all financial tables.
- [ ] **Auth Flow:** Next.js Middleware-guarded dashboard with Supabase Auth (OTP/Email).
- [ ] **Mobile Layout:** Tailwind-based "Command Center" dashboard (Lena/Dena totals).

## Phase 2 — WhatsApp Integration (Weeks 3-4)
**Goal:** Enable "Headless" bookkeeping.

- [ ] **Webhook Listener:** Next.js Route Handler to receive messages from WhatsApp Cloud API.
- [ ] **NLP Parser:** Simple logic to convert WhatsApp text (e.g., "Bill 2000 paid") into DB entries.
- [ ] **Automated Nudges:** Cron job (via Supabase Edge Functions) to fire reminder templates to overdue customers.

## Phase 3 — Intelligent Supplier Tools (Weeks 5-6)
**Goal:** Automate payables and invoice tracking.

- [ ] **OCR Engine:** Integration with OpenAI/Tesseract to parse uploaded invoice photos.
- [ ] **Supplier Portal:** Management of vendor credit terms and payment schedules.
- [ ] **Cash Flow Widget:** Real-time calculation of "Available for Spending" vs. "Reserved for Bills".

## Phase 4 — Scale & Performance (Week 7+)
**Goal:** Optimize for local infrastructure.

- [ ] **PWA Support:** Enable "Add to Home Screen" and offline caching for markets with spotty 3G/4G.
- [ ] **Local Payment Links:** API integration with JazzCash/EasyPaisa for one-click recovery.
- [ ] **Analytics:** Exportable PDF "Khata Statements" for audit purposes.