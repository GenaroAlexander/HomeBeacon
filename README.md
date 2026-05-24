# HomeBeacon

**Local lead generation platform for home improvement contractors in Pasco County, FL.**

Live: [homebeacon.vercel.app](https://homebeacon.vercel.app)

---

## What It Is

HomeBeacon is a full-stack lead generation product built to connect homeowners in Wesley Chapel and Zephyrhills, FL with a single vetted local contractor — not a marketplace, not an auction. One form submission goes to one contractor.

The model is deliberately anti-Angi/HomeAdvisor: no bidding wars, no lead reselling, no cold call spam. Homeowners get one trusted contact. Contractors get pre-qualified leads with full project context before making the first call.

---

## Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Icons | lucide-react |
| API | Next.js Route Handlers |
| Deployment | Vercel |

---

## Features

- **Service landing pages** — dedicated SEO-optimized pages for Home Additions, ADUs/In-Law Suites, and Home Generators with local market pricing, FAQ, and embedded lead forms
- **Lead capture API** — `POST /api/leads` validates, timestamps, and persists form submissions server-side; `GET /api/leads` returns the full lead log for review
- **LeadForm component** — reusable, controlled React form with `defaultService` and `compact` props; handles submitting/success/error states
- **Partner pitch page** — `/partner` is a noindexed sales deck built for contractor meetings: package options, revenue share model, attribution commitments, and how-it-works flow
- **Mobile-responsive** — full layout works across breakpoints with a collapsible mobile nav

---

## Architecture Notes

**Tailwind v4** — uses the new CSS-first config (`@import "tailwindcss"` + `@theme inline` in `globals.css`) instead of `tailwind.config.ts`. Custom brand tokens (`navy-900`, `amber-500`) are defined as CSS variables and consumed directly in className strings.

**Route Handlers** — leads are persisted to a flat `leads.json` file via Node's `fs` module. Intentionally simple for MVP — no external DB dependency, no auth overhead, easy to inspect. Natural next step is a Postgres or Supabase backend once volume justifies it.

**noindex on /partner** — the contractor pitch page is excluded from search indexing by design. It exists for direct-link sharing in sales meetings, not organic discovery.

**Exclusive lead routing** — architected for a single contractor partner per service category. Lead forms collect name, phone, email, service type, project description, and timeline — giving the contractor a complete picture before first outreach.

---

## Local Development

```bash
git clone https://github.com/GenaroAlexander/homebeacon.git
cd homebeacon
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To view submitted leads locally:
```
GET http://localhost:3000/api/leads
```

---

## Business Model

HomeBeacon operates on two partnership tiers:

- **Revenue Share** — 5-8% of closed jobs. No monthly commitment, pay only on conversion.
- **Marketing Partner** — $400-600/month retainer + 3% revenue share. Includes dedicated landing pages, monthly SEO content, and priority lead routing.

---

## Roadmap

- [ ] Supabase or Postgres backend for lead storage
- [ ] Contractor dashboard to view and track lead status
- [ ] Tracked phone numbers per campaign for attribution
- [ ] Email/SMS notification on new lead submission
- [ ] Expand to additional Pasco County service categories
