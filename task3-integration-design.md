# Task 03 — Integration Design

## End-to-end architecture

When a patient submits the consultation form, a JavaScript `fetch()` call on the landing page 
sends the form payload (name, phone, clinic preference, source, timestamp) to a **serverless 
function I control** — hosted on Vercel or Cloudflare Workers (free tier). This function 
handles all three downstream actions in sequence.

**I chose a direct serverless API approach** over Zapier/Make or HubSpot's native form embed 
for one specific reason: HubSpot's native embed and Zapier both use HubSpot's default 
deduplication logic, which deduplicates contacts **by email address**. This form collects no 
email. In the Indian healthcare context, phone number is the right identity key — and I need 
to control that logic explicitly.

**Step 1 — HubSpot contact upsert.**
The function calls the HubSpot Contacts API using `PATCH /crm/v3/objects/contacts/{phone}` 
with `idProperty=hs_phone_number` — using phone as the lookup key instead of email. 
If the contact exists, it updates `clinic_preference` and adds a timestamped activity note. 
If it doesn't exist, it creates a new contact with: `Name`, `Phone`, 
`Clinic Preference`, `Source = "Google Ads - Consultation Landing Page"`, 
`Lead Status = "New Enquiry"`. 

**The phone deduplication problem:** HubSpot's default deduplication is on email, not phone. 
If two patients submit with the same phone number (or the same patient submits twice), a 
naive integration creates duplicate contacts. My fix: before creating, the function calls 
`GET /crm/v3/objects/contacts/search` filtering by `hs_phone_number = submitted_phone`. 
If a match is found, it updates that existing record. If not, it creates a new one. 
Phone is also configured as a unique property in HubSpot's property settings to enforce this 
at the CRM level as a secondary guardrail.

**Step 2 — WhatsApp confirmation via Karix.**
Immediately after the HubSpot write succeeds, the function calls the Karix WhatsApp 
Business API with a pre-approved template message, passing the patient's name and a 
confirmation text. This runs synchronously in the same function — no queue, no scheduler 
delay added on top of network latency — so the SLA starts from form submit, not from a queue 
worker waking up.

**Step 3 — Google Ads conversion.**
A separate call to the Google Ads Conversions API fires `consultation_form_submitted` with 
the conversion timestamp. This is decoupled from Steps 1 and 2 — a Karix failure never 
blocks the conversion signal.

---

## Biggest failure point and fallback

The single biggest failure point is the **Karix API call failing silently** — the HubSpot 
contact is created successfully, but the patient gets no confirmation, and no one knows until 
the patient complains. 

Fallback: the function writes `whatsapp_status: "pending"` on the HubSpot contact at 
creation time. A separate scheduled job (cron every 60 seconds) queries HubSpot for any 
contacts still `pending` after 90 seconds and retries the Karix call up to 3 times. After 3 
failures, it flips to `whatsapp_status: "failed"` and creates a HubSpot Task assigned to the 
front-desk team to call the patient manually. No lead is lost silently.

---

## WhatsApp 2-minute SLA — what breaks it and how to monitor

Three things could break the 2-minute SLA:

1. **Karix rate limiting** — if a campaign drives a spike of simultaneous submissions, Karix 
   may throttle. Fix: implement exponential backoff in the retry logic, and pre-notify Karix 
   before large campaign launches to request a temporary rate limit increase.

2. **Template rejection** — WhatsApp can reject a template message if a variable (e.g. 
   patient name) contains unexpected characters. Fix: sanitise name input before passing to 
   Karix (strip special characters), and log rejections as a separate error type.

3. **Serverless cold starts under load** — a sudden traffic spike can cause the first few 
   function invocations to take 1-2 seconds extra. Fix: use Cloudflare Workers instead of 
   AWS Lambda — Workers have no cold start problem.

**Monitoring:** log `form_submitted_at` and `whatsapp_sent_at` timestamps to a simple 
database table (e.g. Supabase or PlanetScale free tier). A dashboard query alerts if the 
average delta exceeds 90 seconds in any 30-minute rolling window, giving time to investigate 
before the SLA is breached at scale.