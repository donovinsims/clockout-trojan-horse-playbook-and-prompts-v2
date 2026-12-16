Load for: Tool 5, Voice-to-Proposal, voice dispatcher, Web Speech API, truck-to-PDF, Business Brain bridge, Master Prompt 5

# Tool #5: The "60-Second Voice-to-Proposal & Status Update" Dispatcher

## 1. Strategic Purpose & Psychology

This is your highest-ticket closing weapon ($2,995 to $15,000+ deals) because it solves a psychological reality almost every AI builder misses: **busy local owners and field operators in their 40s–60s freeze in front of an empty text box, and they hate typing proposals at 9:30 PM after a long day**.

When an owner taps one giant **"Tap to Talk"** button in their truck after walking a job site, rambles naturally for 45 seconds, and watches **three finished deliverables** compile in 10 seconds:
1. A clean, branded **1-Page Proposal / Scope PDF** ready to hand or email to the client.
2. A warm, plain-English **Customer / Property Owner Status Update** (SMS & Email).
3. A bulleted **Field-to-Office / Crew Action Checklist** so nothing gets forgotten on the drive back.

...they immediately picture buying back 8 to 12 hours of evening paperwork every single week.

## 2. $0 Voice & Extraction Architecture

- **Voice Input ($0):** Uses the browser's built-in **Web Speech API (`window.SpeechRecognition || window.webkitSpeechRecognition`)** for live continuous dictation with zero Whisper API costs.
- **Instant Fallback & Demo Button:** Automatically supports typing/pasting on browsers without SpeechRecognition AND includes a 1-click **"Load Sample 45-Second Truck Ramble"** button (`tool5_voiceDispatch.sampleTranscript`) so any prospect on desktop or mobile can experience the magic immediately.
- **Extraction Engine ($0 Default + Optional AI):**
  - Default ($0): Clean TypeScript heuristic/regex parser extracts Client Name, Location/Address, Dollar Amounts (`$X,XXX`), Timeline/Start Window, Scope Bullets, and Internal Crew Action Items cleanly.
  - Optional AI Mode: If `VITE_GEMINI_API_KEY` is present in `.env`, sends the raw transcript to `gemini-3.1-flash-lite` requesting strict JSON matching the exact same schema.

## 3. Best Targets From Your 96-Lead Spreadsheet

- **Top 10 Priorities:** **RBG Janitorial** (post-site-walk commercial proposals), **LDR Cleaning & Restoration** (field-to-office job updates), **Door to Door Real Estate & PM** (property owner updates).
- **High-Fit Screening Leads:** **Cross Country Construction**, **MGK Construction**, **Bonavia's Advanced Electric**, **Tree Care Enterprises**, **Forest City Consulting**, **Events Enkapsulated**, **Fine Mindz** (photography), **Papa's Garage** / **Alpine Body Shop** (repair status updates), **Security Alarm of Rockford LLC** (commercial quotes — no credentials).

## 4. Monetization Bridge to Clockout (The "Business Brain" Upsell)

This tool opens the door to your highest-value retainer: *"Right now this formats whatever price you say out loud. When Clockout installs your company's Business Brain—wired to your real pricing book, past proposals, QuickBooks/CRM, and email—speaking for 45 seconds in your truck drafts an accurate, margin-checked quote and logs the job automatically."*

---

## 5. Master Prompt for Lovable / Codex (Copy & Paste)

```text
ROLE & QUALITY BAR:
You are a senior product engineer building a mobile-first field utility app called the "60-Second Voice-to-Proposal & Status Update Dispatcher", dynamically branded via `/src/config/client.config.json`. Aesthetic: rugged clarity meets executive polish—high-contrast light mode (`#FFFFFF` cards on `#F8FAFC` surface, 1px `#E2E8F0` borders), massive thumb-friendly controls, crisp Inter/Geist typography, tabular numbers for pricing, and zero dark neon/AI slop.

ZERO-COST VOICE & EXTRACTION ARCHITECTURE:
1. Voice Capture ($0): Integrate the browser's built-in Web Speech API (`window.SpeechRecognition || window.webkitSpeechRecognition`) with `continuous = true` and `interimResults = true` so spoken words stream live into the transcript box. Show a clean live recording timer (`00:18`) and subtle animated pulse ring while recording.
2. Graceful Fallback + 1-Click Demo: If the browser doesn't support SpeechRecognition or microphone permission is denied, never crash—display a subtle "Mic unavailable — type, paste, or load sample below" note. Always provide a prominent **"Load Sample 45-Second Truck Ramble"** button pulling from `tool5_voiceDispatch.sampleTranscript` so any prospect can test immediately.
3. Structured Extraction ($0 Default + Optional Free-Tier AI):
   - Default Mode ($0): Build a smart, reliable TypeScript parser that extracts `clientName`, `location`, `estimatedPrice` (matching currency patterns like `$3,150`), `timeline`, `scopeItems[]`, `customerSummary`, and `crewActionItems[]` cleanly from any spoken ramble (with sensible editable fallbacks if a detail wasn't mentioned).
   - Optional AI Mode: Only if `import.meta.env.VITE_GEMINI_API_KEY` exists in `.env`, send the transcript + business context to `gemini-3.1-flash-lite` requesting strict JSON matching the exact same TypeScript interface; fall back silently to the local parser on error.

BUILD THIS EXACT 2-STAGE UX:

STAGE 1 — THE 60-SECOND CAPTURE DESK
- Clean business header (Logo/Initials + `businessName` + `tool5_voiceDispatch.headline`).
- Large, tactile circular **"Tap to Talk"** / **"Stop Recording"** microphone button centered cleanly with live timer + "Load Sample 45-Second Truck Ramble" pill button right beneath it.
- Live editable transcript textarea (so users can dictate, tweak a word, or paste raw notes).
- Mode selector pills: `[ Full Package: Proposal + Status + Crew Brief ]` (default) | `[ Quick Status Update Only ]`.
- Primary CTA button: **"Compile Proposal & Updates ->"** (brief 400ms clean progress transition for tactile feedback).

STAGE 2 — 3 READY-TO-SEND OUTPUT TABS (ALL INLINE-EDITABLE)
- **Tab 1: Branded 1-Page Proposal / Scope Sheet**
  - Styled like a real, executive print document: Top header bar with business logo/initials, `businessName`, `city`, `phone`, Date, and "Prepared For: [Client Name]".
  - Editable fields directly on the sheet (Client Name, Property/Site Location, Estimated Investment Box, Target Timeline, Editable Bulleted Scope of Work, and `tool5_voiceDispatch.standardTerms`).
  - Action Bar: **"Export Clean 1-Page PDF (Print)"** backed by strict `@media print` CSS that hides all navigation, buttons, and footer chrome so the exported PDF looks like a bespoke agency proposal, plus **"Copy Proposal Text"**.
- **Tab 2: Customer / Owner Status Update**
  - Two clean cards: (a) Concise **SMS Update** (<300 chars, plain English, zero robotic tone) and (b) Crisp **Plain-Text Email Update** with Subject line. Each with inline editing and 1-click **"Copy"**.
- **Tab 3: Field-to-Office / Crew Action Checklist**
  - Clean interactive checklist of internal logistics extracted from the voice note (equipment to load, materials needed, scheduling follow-ups, office alerts) with 1-click **"Copy for Crew Group Text"**.

FOOTER:
- Clean `clockoutBridge` banner explaining how Clockout wires this standalone dispatcher into their real pricing book, CRM, QuickBooks, and inbox so a 45-second voice note runs their entire post-walkthrough workflow automatically.
```
