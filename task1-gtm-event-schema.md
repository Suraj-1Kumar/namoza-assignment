# Task 01 — GTM Event Schema (OrthoNow)

## Complete Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|---|---|---|
| `booking_step_1_complete` | Custom Event (dataLayer push by front-end dev on Step 1 "Next" click) | `clinic_location`, `specialty`, `step_number: 1` | Funnel Exploration Step 1, "Booking Started" audience |
| `booking_step_2_complete` | Custom Event (dataLayer push by front-end dev on Step 2 "Next" click) | `clinic_location`, `preferred_date`, `has_phone_number: true`, `step_number: 2` | Funnel Exploration Step 2, "Step 2 Drop-off" audience |
| `booking_confirmed` | Custom Event (dataLayer push by front-end dev on Step 3 final submit) | `clinic_location`, `specialty`, `booking_id`, `step_number: 3` | Funnel Exploration Step 3, primary conversion, Google Ads import |
| `call_now_click` | GTM Click Trigger — Just Links, filtered where Click URL contains `tel:` | `page_location`, `clinic_location`, `click_text` | Engagement report, "High Intent — Called" audience |
| `whatsapp_widget_click` | GTM Click Trigger — All Elements, filtered on Click Classes matching WhatsApp widget OR Click URL contains `wa.me` | `page_location`, `widget_position: "floating"`, `click_text` | Engagement report, "High Intent — WhatsApp" audience |
| `patient_guide_form_submit` | Custom Event (dataLayer push on gated form success, before PDF unlocks) | `form_id`, `page_location`, `lead_type: "guide_download"` | Micro-conversion, "Top of Funnel Leads" audience |
| `patient_guide_download` | GTM Click Trigger — Just Links, filtered where Click URL ends with `.pdf` | `file_name`, `file_url`, `page_location` | Content engagement report |
| `clinic_page_view` | GTM Page View trigger, filtered on Page Path matching clinic URL pattern | `clinic_location`, `city`, `page_path` | "Clinic Page Viewers" audience, per-location report |
| `blog_scroll_25` | GTM Scroll Depth trigger — 25% vertical threshold | `page_path`, `blog_category`, `percent_scrolled: 25` | Engagement baseline |
| `blog_scroll_75` | GTM Scroll Depth trigger — 75% vertical threshold | `page_path`, `blog_category`, `percent_scrolled: 75` | "Engaged Reader" retargeting audience |
| `blog_read_complete` | GTM Scroll Depth 90% + Timer (60s on page) — via custom JS trigger | `page_path`, `blog_category`, `time_on_page` | "Qualified Reader" nurture audience |

---

## 3-Step Booking Form — Funnel Tracking

### Why GTM cannot handle this automatically

GTM has no way to know a user moved from Step 1 to Step 2 in a JS-driven multi-step form.
There is no page reload, no URL change, no native DOM "step complete" event.
GTM only responds to what it can see: pageviews, clicks, or custom dataLayer pushes.

**This means:** the front-end developer must explicitly call `window.dataLayer.push({...})` inside the JavaScript that handles the "Next" button at the end of each step.

**Who does what:**
- **Front-end dev** → writes `dataLayer.push()` inside the form's step-transition handlers
- **Me (the GTM/analytics developer)** → creates the Custom Event triggers in GTM, builds GA4 event tags, maps the parameters to GA4 dimensions, builds the Funnel Exploration

If I need to brief the dev team on Step 2 specifically, I'd say: *"In the click handler for the Step 2 Next button — after validation passes but before rendering Step 3 — push this exact object to `window.dataLayer`. Don't push it on page load or on render, only on confirmed step completion. And don't include the raw phone number in the push; just send a boolean."*

---

### DataLayer Push — Step 1 (Location + Specialty selected)

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar - Bengaluru",
  "specialty": "Knee & Joint Replacement"
}
```

### DataLayer Push — Step 2 (Contact details entered)

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar - Bengaluru",
  "preferred_date": "2026-07-10",
  "has_phone_number": true
}
```

> Note: `has_phone_number` is a boolean — raw phone numbers are never pushed to the dataLayer because dataLayer data can be picked up by any tag firing from GTM (including third-party ad pixels), creating a PII risk.

### DataLayer Push — Step 3 (Booking confirmed)

```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar - Bengaluru",
  "specialty": "Knee & Joint Replacement",
  "booking_id": "ORTH-2026-04821"
}
```

---

### GA4 Funnel Exploration Setup

1. In GA4 → Explore → Create new Funnel Exploration
2. Step 1: Event name equals `booking_step_complete` AND `step_number` = 1
3. Step 2: Event name equals `booking_step_complete` AND `step_number` = 2
4. Step 3: Event name equals `booking_step_complete` AND `step_number` = 3
5. Set funnel type to **Open** initially (users can enter at any step) to see full drop-off picture
6. Add `clinic_location` as a **breakdown dimension** — this is where the actionable insight lives, because drop-off between Step 1 and Step 2 likely differs by clinic (availability, specialty naming clarity, etc.)
7. Use the "Elapsed time" view to spot steps where users stall before dropping — stalling = UX problem (confusing date picker, unclear options), not content problem

---

## Google Ads Conversion Action

**Import `booking_confirmed` (Step 3) as the primary conversion action.**

Reason: It's the only event representing a completed booking — actual business value delivered.

`call_now_click` and `whatsapp_widget_click` are intent signals but they're clicks — importing them as the optimization target trains Smart Bidding to chase cheap clicks, not appointments. Google Ads' automated bidding (Target CPA / Maximize Conversions) performs best when optimising toward the event closest to real revenue. For a healthcare clinic, that is a confirmed booking, not a button click.

I'd still import `call_now_click` as a **secondary conversion (Observe only, not bid)** for visibility — some patients call instead of completing the form. But it would not be selected for bid optimisation.