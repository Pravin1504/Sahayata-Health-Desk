# Sahayata Health Desk — Mini Healthcare Support Web App (Concept Prototype)

A single-page prototype for a small healthcare NGO ("Sahayata") that runs
free community health camps. It combines one register for two audiences —
people asking for support and volunteers offering it — with a help-desk
widget that answers common questions.

## Live demo / how to view
This is a single static file (`index.html`), so it needs no build step or
server. To view it locally, just open `index.html` in a browser.

**To host it live (required for submission):** drag-and-drop the project
folder onto [Netlify Drop](https://app.netlify.com/drop), or run
`npx vercel` / `npx serve` from this folder — either takes under a minute
since there's nothing to build. I'm leaving that final hosting step to you
since I don't have the ability to create external hosting accounts, but the
app itself needs zero configuration to deploy.

## Tech stack
- **Plain HTML/CSS/JS** — no framework, no build tooling, no dependencies
  beyond two Google Fonts. Chosen deliberately: an NGO with a small tech
  budget can hand this single file to any volunteer developer, or paste it
  into a CMS, with nothing to install.
- All interactivity (the form, the token generator, the FAQ matching) runs
  client-side. There is no backend in this prototype — see below for how
  that would change for a real deployment.

## What's in the form
One register, toggled between two modes:
- **Patient support** — name, phone, area, what they need help with, and
  an urgency level (routine / soon / urgent).
- **Volunteer** — same base fields, plus the skill they're offering
  (nurse, doctor, translator, logistics, etc.) and their availability.

Submitting issues a mock "token number" (styled after the token system used
at Indian OPD/clinic counters) so the flow feels familiar to both patients
and field coordinators used to a paper logbook. In a real deployment this
submit handler would POST to a backend and the token would be a real queue
number, not a random client-side one.

## The AI / automation idea: an FAQ help desk
The widget under "Ask the desk" answers the questions a camp coordinator
gets asked on every single call: camp timings, whether the service is
free, how to register, how to volunteer, whether documents are needed, and
what to do in an emergency (it deliberately redirects emergencies to a real
emergency number rather than trying to handle them).

**In this prototype it's rule-based** (simple keyword matching in
JavaScript) so the demo works with zero API keys and zero cost — appropriate
for a concept-stage NGO tool that might get very light traffic.

**The upgrade path to a real AI assistant:**
1. Swap the keyword-matcher for a call to an LLM (e.g. the Claude API),
   with a short system prompt listing the NGO's actual camp schedule,
   locations, and services, plus a hard instruction to redirect anything
   emergency- or diagnosis-shaped to a phone number instead of answering.
2. Log unanswered questions from the rule-based version first — they're a
   free, ready-made list of what the system prompt needs to cover before
   turning on the real model.
3. Add a lightweight **auto-summary** for coordinators: once a day, an LLM
   call could turn the register entries into a one-paragraph brief per camp
   ("14 new patient entries, 3 marked urgent, 2 volunteer sign-ups, most
   common need: follow-up for diabetes checks") so a coordinator can triage
   a shift in 30 seconds instead of reading every row.

## NGO use-case
Small health NGOs often run registration through a paper register or a
WhatsApp number a single coordinator monitors — both fall over as soon as
demand grows past what one person can track by hand, and volunteer sign-up
gets lost in the same inbox as patient requests. This prototype keeps the
zero-friction, no-login feel of a paper register (no ID upload, no
payment, no account) while making entries structured, timestamped in a
real backend, and instantly separable by urgency and role — and gives the
coordinator's most repeated phone calls to a bot instead, freeing their
time for the calls that actually need a human.

## Known limitations (concept-level, by design)
- No backend/database — entries aren't actually saved anywhere.
- No SMS/call integration — "a coordinator will call you" is a promise the
  UI makes, not something the code executes.
- FAQ answers are hard-coded, not model-generated.
- No authentication — a real deployment would need at least a login for
  coordinators viewing patient data, given the sensitivity of health
  information.
