# OrthoNow — Namoza Developer Assignment

**Candidate:** Suraj [Your Last Name]  
**Submission Date:** July 2026

---

## What's in this repo

| File | Task |
|---|---|
| `task1-gtm-event-schema.md` | GTM event schema, booking funnel dataLayer JSON, GA4 funnel setup |
| `task2-landing-page.html` | Single-file landing page with GTM dataLayer push on form submit |
| `task3-integration-design.md` | HubSpot + Karix WhatsApp + Google Ads integration architecture |

---

## How to run Task 2 locally

1. Download `task2-landing-page.html`
2. Double-click it — it opens directly in any browser, no server needed
3. Open DevTools (F12) → Console tab
4. Fill the form and click submit
5. You will see the `consultation_form_submitted` dataLayer push logged in the console

## How to get the PageSpeed score

1. Go to https://pages.github.com
2. In this repo: Settings → Pages → Source: Deploy from branch → branch: main → /root
3. Wait 2 minutes, then visit: `https://YOUR_USERNAME.github.io/orthonow-namoza-assignment/task2-landing-page.html`
4. Go to https://pagespeed.web.dev → paste that URL → Run on Mobile

---

## Loom walkthrough structure

- **0:00–2:00** Task 1 — schema decisions, who writes the dataLayer push
- **2:00–5:00** Task 2 — live form demo, console showing dataLayer event firing
- **5:00–8:00** Task 3 — integration architecture, HubSpot phone dedup explanation