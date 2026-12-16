Load for: Tool 3, Zero-Phone-Tag Matchmaker, service recommender, intake portal, regulated guardrail, Master Prompt 3

# Tool #3: The "Zero-Phone-Tag" Service Matchmaker & Intake Portal

## 1. Strategic Purpose & Psychology

Over **41% of your 96 prospects** suffer from the exact same front-desk drain: complex service menus, multi-variable options, or messy onboarding steps that force staff to answer the same 6 questions over the phone 20 times a day.

The **Zero-Phone-Tag Matchmaker** solves this in 45 seconds:
- Asks 4–5 plain-English questions one card at a time (zero intimidating forms).
- Matches the customer deterministically to the exact right package, equipment, event tier, or maintenance route.
- Outputs **two high-value assets simultaneously**:
  1. **Customer Readiness Checklist** (what to bring, vaccine/deposit/document steps, transparent ballpark).
  2. **Staff Handoff Ticket** (toggleable "Owner View" drawer showing the pre-qualified summary that replaces a 12-minute intake call).

## 2. Built-In Regulated Industry Guardrail

Because **15 of your 96 leads** sit in sensitive sectors (dental, chiro, PT, vet, law, CPA/tax, financial, mortgage, insurance, daycare, security), Tool #3 checks `meta.regulatedMode`. When `true`, it automatically renders a crisp compliance notice restricting the portal strictly to **non-sensitive administrative routing and generic preparation checklists**—zero PHI, zero confidential legal/tax data, zero minor-child info.

## 3. Technical Architecture & Cost

- **API Cost:** **$0.00** (100% deterministic rule-scoring engine in TypeScript, 0ms instant response, zero hallucination risk).

## 4. Best Targets From Your 96-Lead Spreadsheet

- **Top 10 Priorities:** **Lincoln Rent-All & Sales** (equipment/attachment finder), **Puppy Powers Dog Care & Training** (training/boarding/grooming matchmaker + vaccine checklist), **Fatt Cat Cafe** (event qualifier & deposit checklist), **Door to Door Real Estate & PM** (tenant maintenance triage + DIY deflection).
- **High-Fit Screening Leads:** **Holmertz CPA**, **Oakberry Capital**, **Title Underwriters Agency**, **ImageLab Med Spa**, **173 Storage**, **Stonebridge Kennels**, **American Tires & Auto Care**, **Clean Rite Auto Detailing**, **Ambiance Cuisine Cocktails & Catering**, **Pepper Creek** (florist), **Beauty in Motion Dance Arts**.

---

## 5. Master Prompt for Lovable / Codex (Copy & Paste)

```text
ROLE & QUALITY BAR:
You are a senior product engineer building an interactive, frictionless 45-second "Zero-Phone-Tag" Service Matchmaker & Readiness Portal for a local business. Aesthetic: refined hospitality/concierge minimalism—generous whitespace, crisp #FFFFFF cards on #F8FAFC surface, tactile selectable option cards with subtle border highlights, clean typography (Inter/Geist), and dynamic brand palette loaded strictly from `/src/config/client.config.json`.

COMPLIANCE GUARDRAIL (MANDATORY):
- Check `meta.regulatedMode` from `/src/config/client.config.json`.
- If `true`, prominently display a calm, trustworthy neutral compliance banner directly beneath the header showing `meta.regulatedDisclaimer` (explaining this is an administrative routing & checklist helper only—do not enter confidential medical, legal, financial, or minor-child records).

ARCHITECTURE ($0 DETERMINISTIC ENGINE):
- 100% client-side React + TypeScript + Tailwind CSS + Lucide icons. $0 API cost, instant 0ms matching.
- Score user selections deterministically against `tool3_matchmaker.packages` by counting matching `matchRule` key-value pairs (highest match score wins; gracefully falls back to the first package if tied).

BUILD THIS EXACT INTERACTIVE FLOW:

1. CLEAN HERO HEADER
- Business logo/initials badge + `tool3_matchmaker.headline` + `subheadline` + crisp "Takes under 45 seconds" pill badge + "Restart" button when past Step 1.

2. GUIDED STEP-BY-STEP QUESTIONNAIRE (ONE QUESTION AT A TIME)
- Render questions dynamically from `tool3_matchmaker.questions` as large, clickable cards (full keyboard support, Back button, smooth top progress bar showing "Step X of Y").
- Desktop: Clean 2-column layout with the active question on the left and a live "Your Selections" summary panel on the right showing how answers are narrowing down the recommendation. Mobile: collapsible compact summary pill.
- Include a subtle "Demo Shortcut: Auto-Fill Sample Customer" link in the top corner so a business owner reviewing your Loom link can jump straight to the matched result in 1 click if desired.

3. INTELLIGENT MATCH RESULT + CUSTOMER READINESS CHECKLIST
- Display a high-trust Recommendation Card containing:
  - "Best-Fit Recommendation" badge + Matched Package Name
  - Transparent Price Range & Expected Duration side-by-side pills
  - "Why This Fits Your Situation" plain-English callout
  - Interactive **Customer Readiness Checklist** (`customerChecklist`) with real clickable checkboxes, completion counter ("2 of 4 ready"), and 1-click **"Copy My Readiness Checklist"** button.
  - Primary CTA button: "Lock In This Option / Request Booking" (displays a clean confirmation state summarizing the next step).

4. STAFF HANDOFF PREVIEW ("OWNER VIEW" DRAWER)
- Include a prominent toggle bar below the result: **"Preview What Your Front Desk Receives ->"**
- Opens a clean, structured **Staff Intake Ticket** showing:
  - Matched Package & Pre-Qualified Budget Tier
  - Bullet-by-bullet Lead Answers Summary
  - Customer Readiness Status
  - 1-Click **"Copy Structured Intake Ticket"** button (formatted cleanly for SMS/CRM/email) so the owner instantly sees how this removes 10–15 hours/week of repetitive phone tag.

5. CLOCKOUT BRIDGE FOOTER
- Render `clockoutBridge` explaining clearly how Clockout embeds this directly on their website and connects it to live calendar booking, deposits, and automated SMS reminders.
```
