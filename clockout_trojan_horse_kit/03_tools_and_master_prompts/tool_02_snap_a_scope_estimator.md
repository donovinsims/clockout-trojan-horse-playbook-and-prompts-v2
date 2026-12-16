Load for: Tool 2, Snap-a-Scope, photo estimator, visual intake, job brief, Master Prompt 2

# Tool #2: "Snap-a-Scope" Photo & Spec-to-Job-Brief Estimator

## 1. Strategic Purpose & Psychology

At least **25 businesses on your 96-lead spreadsheet** burn hours every single week playing photo text-tag (*"Can you send a wider shot? What are the dimensions? Do you have a vector logo?"*) or driving 30 minutes across Winnebago County just to discover a prospect has a $300 budget for a $4,000 job.

**Snap-a-Scope** flips that dynamic:
- **For the prospect's customer:** Upload 1–3 photos straight from their phone, tap job type and rough size, answer 2–3 quick questions, and immediately receive a transparent, non-binding ballpark range.
- **For the business owner:** Instantly receives a structured, dispatch-ready **Job Brief** with the uploaded photos embedded, urgency severity flagged (Emergency / Priority / Standard), red-flag checklist, and a 1-click follow-up text.

## 2. $0 Dual-Mode Architecture (Why You Don't Need Paid Vision Models)

- **Mode 1 (DEFAULT — $0.00/month):** Runs **100% client-side in the browser** with zero API keys. Photos render immediately via browser base64 previews inside the Job Brief, while JavaScript deterministically calculates `baseMin * multiplier` to `baseMax * multiplier` and assigns urgency badges from `client.config.json`.
- **Mode 2 (OPTIONAL FREE-TIER VISION):** If `enableVisionApi: true` AND `VITE_GEMINI_API_KEY` is present in `.env`, the app optionally calls `gemini-3.1-flash-lite` (free on Google AI Studio with no credit card) to append an "AI Visual Inspection Notes" block. If no API key exists or the API hits a rate limit, it **falls back silently to Mode 1** so your demo never breaks in front of a client.

## 3. Best Targets From Your 96-Lead Spreadsheet

- **Top 10 Priorities:** **LDR Cleaning & Restoration** (damage triage), **ShawCraft Sign Co.** (artwork & storefront spec pre-flight), **Possessions Resale, Consignment & Estates** (consignor furniture/estate intake), **StraightLine Moving** (room-count move estimator).
- **High-Fit Screening Leads:** **McKee Professional Painting**, **EZ Junk Hauling LLC**, **Unitrim Cement & Landscaping**, **Blues Pressure Washing**, **Ramos Wood Floors LLC**, **Martin Exteriors Roofing & Siding**, **Alpine Body Shop**, **Mary's Market** (custom bakery orders), **J Kamin Jewelers** (custom jewelry).

## 4. Monetization Bridge to Clockout

Let the owner test their own branded link on their phone using the 1-click **"Load Sample Submission"** button. Then deliver the upgrade line: *"This intake front-end is yours for free. When you're ready for every photo submission to automatically create a job ticket, text the customer a booking link, and follow up if they ghost, that's what Clockout wires in."*

---

## 5. Master Prompt for Lovable / Codex (Copy & Paste)

```text
ROLE & QUALITY BAR:
You are a senior product engineer building a mobile-first "Snap-a-Scope" visual intake and instant ballpark estimator for a local service business. Aesthetic: ultra-clean, high-trust light-mode field utility app—crisp #FFFFFF cards on #F8FAFC surface, 1px #E2E8F0 borders, large thumb-friendly tap targets, clear typography (Inter/Geist), tabular numbers for pricing, and zero neon/AI clichés. Load ALL branding, services, multipliers, qualifying questions, disclaimers, and Clockout CTA text strictly from `/src/config/client.config.json`.

CORE ARCHITECTURE ($0 ZERO-API DEFAULT + OPTIONAL FREE-TIER VISION):
- Mode 1 (DEFAULT — $0/month): Works 100% client-side with ZERO API keys required. Customers upload 1 to 3 photos (stored in browser memory as data URL previews), pick job type (`jobTypes`), pick size/scope (`sizeMultipliers`), and answer `qualifyingQuestions`. Deterministic TypeScript calculates the exact non-binding ballpark range (`Math.round(baseMin * multiplier)` to `Math.round(baseMax * multiplier)`), assigns the urgency tier (`EMERGENCY`, `PRIORITY`, or `STANDARD`), and compiles a structured, printable/copyable Owner Job Brief with the photos embedded.
- Mode 2 (OPTIONAL FREE-TIER VISION): Only if `tool2_snapScope.enableVisionApi === true` AND `import.meta.env.VITE_GEMINI_API_KEY` is non-empty, compress uploaded images client-side and call `gemini-3.1-flash-lite` with `visionFocusPrompt` to append an optional "Visual Inspection Notes" block (visible materials/conditions + 3 estimator follow-up questions). Wrap in strict try/catch so missing keys or API errors gracefully default to Mode 1 without ever showing an error screen.

TOP DEMO CONTROL BAR (BUILT FOR SHOWING THE BUSINESS OWNER):
- Prominent segmented view toggle: `[ Customer View (What Buyers See) ]` | `[ Owner Job Brief View (What Lands on Your Phone) ]`
- Include a 1-click **"Load Sample Submission"** button in the top bar that pre-populates a realistic local customer, scope selections, answers, and clean placeholder photo cards so an owner can experience the full output in 3 seconds without uploading a photo from their camera roll.

CUSTOMER VIEW FLOW (3 FAST STEPS WITH PROGRESS BAR):
- Step 1 — Scope & Size: Large clickable cards for `jobTypes` + clean selector pills for `sizeMultipliers`.
- Step 2 — Photos & Quick Questions: Drag-and-drop upload zone + mobile native camera input (`accept="image/*" capture="environment"`, max 3 photos with thumbnail preview and remove button) + tappable pills for every item in `qualifyingQuestions`.
- Step 3 — Contact & Submit: Name, Phone, City/ZIP, Optional Notes -> Primary CTA button: "Generate Instant Ballpark & Job Brief".

RESULTS SCREEN (INSTANT DUAL PAYOFF):
- In Customer View: Clean ballpark range hero card (e.g., "$1,980 – $5,775"), urgency badge, clear `estimateDisclaimer` callout, and "Request On-Site Confirmation" action card.
- In Owner Job Brief View: Dispatch-ready single-sheet card displaying:
  - Color-coded Priority Badge (Red EMERGENCY / Amber PRIORITY / Slate STANDARD)
  - Customer Name, Phone, Location, Timestamp
  - Attached Photo Grid (thumbnails clickable to inspect full-size in a lightbox modal)
  - Structured Scope Breakdown, Answers Summary, & Calculated Ballpark Range
  - Auto-generated "Estimator Prep Checklist" & Optional Visual Inspection Notes (if Mode 2 active)
  - 1-Click Action Buttons: "Copy Brief for Crew SMS", "Print / Save Job Brief PDF" (with clean `@media print` CSS), and "Copy Customer Follow-Up Text".

FOOTER:
- Clean `clockoutBridge` bar positioning this standalone app as the visible 1% front-end that Clockout connects directly into their CRM, SMS, and dispatch calendar.
```
