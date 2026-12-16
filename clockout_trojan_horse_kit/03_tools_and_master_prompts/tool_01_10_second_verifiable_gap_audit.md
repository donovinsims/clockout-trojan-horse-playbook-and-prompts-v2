Load for: Tool 1, 10-second verifiable gap audit, AI search visibility, missed call calculator, Master Prompt 1

# Tool #1: The "10-Second Verifiable Gap" Audit App

## 1. Strategic Purpose & Psychology

Business owners ignore cold emails claiming *"I can save you time with AI."* They **immediately stop and pay attention** when you hand them a concrete, verifiable revenue leak they can check on their own phone in 10 seconds:
1. **Top Half (AI Search Visibility Gap):** Shows 5 real local buyer searches (e.g., *"best emergency plumber in Loves Park IL"*) comparing their Google rank against whether **ChatGPT** and **Perplexity** recommend them—or hand the lead directly to a named local rival.
2. **Bottom Half (Missed-Call & Voicemail Leak Calculator + Live Text-Back Simulator):** Lets the owner drag sliders for average ticket and missed-call rate to see exact monthly dollars bleeding to voicemail, then test-drive a realistic 815 missed-call text-back written in their own company voice.

## 2. Technical Architecture & Cost

- **API Cost:** **$0.00** (100% client-side React + TypeScript + Tailwind CSS).
- **Pre-Work Per Prospect (5 minutes):** Run 5 real local buyer queries manually in Google, ChatGPT, and Perplexity, log the real competitor names into `tool1_gapAudit.aiSearchQueries`, and never fabricate data.
- **Built-In Live Demo Secret:** Includes a hidden `?demo=edit` drawer so if the owner says *"Actually our average ticket is $3,200, not $1,800"* on a Zoom call, you update the math live on screen.

## 3. Best Targets From Your 96-Lead Spreadsheet

- **Universal Opener:** Works across all 66 `Public-evidence fit` businesses.
- **Highest-Converting Verticals:** Plumbing (**A Drop Above Plumbing** once verified), HVAC (**Heat and Chill HVAC**), Roofing (**Martin Exteriors**), Electrical (**Bonavia's Advanced Electric**), Dental (**Rockford Family Dental**), Auto Repair (**Papa's Garage**), Law (**Hardyman & Associates**), Med Spas (**ImageLab Med Spa**), Veterinary (**Roscoe Veterinary Clinic**).

## 4. Monetization Bridge to Clockout

You never pitch on the first email. You send a 90-second Loom walking through *their* live audit URL. Once they agree the missed-call or visibility leak is real, transitioning to Clockout's **$995 Blueprint** or **$2,995+ Automated Missed-Call & Lead Capture System** becomes basic ROI math.

---

## 5. Master Prompt for Lovable / Codex (Copy & Paste)

```text
ROLE & QUALITY BAR:
You are a senior product engineer building an executive-grade B2B diagnostic web app for a local business owner. DO NOT build a generic AI template, purple-gradient SaaS page, or cluttered dashboard. Design a sharp, high-trust, light-mode editorial diagnostic (inspired by Stripe + Linear): crisp #FFFFFF cards, #F8FAFC canvas, 1px #E2E8F0 borders, strong typographic hierarchy (Inter/Geist), tabular numbers (`tabular-nums`) for all currency and metrics, and dynamic primary/accent colors loaded strictly from `/src/config/client.config.json`.

DATA ARCHITECTURE:
- Load ALL business details, branding colors, benchmarks, AI search audit rows, SMS templates, and Clockout CTA text from `/src/config/client.config.json`. Never hardcode company names or copy.
- Support a hidden live-editor drawer triggered when `?demo=edit` is present in the URL (collapsed by default) so the presenter can tweak benchmark numbers live during a Zoom walkthrough without editing code.

BUILD THESE 5 SECTIONS (TOP TO BOTTOM):

1. EXECUTIVE HEADER BAR
- Left: Business logo/initials badge + "{{businessName}} — Live Revenue & AI Visibility Audit" + city/service area pill + audit date.
- Right: Subtle "Prepared by Clockout" pill + "Download 1-Page Audit Summary (Print/PDF)" button backed by clean `@media print` CSS that formats a spotless printable report.

2. SECTION A: THE 10-SECOND VERIFIABLE AI SEARCH GAP
- Title: "Where Local Buyers Are Looking vs. Who Gets Recommended"
- Top KPI summary strip (3 crisp cards): "Local Buyer Queries Audited", "Current AI Visibility Score (%)", and "Top Competitor Capturing Your AI Demand".
- Render a clean comparison table from `tool1_gapAudit.aiSearchQueries` with columns:
  1. Real Local Buyer Search (with a 1-click "Copy Query to Test Yourself" button that flashes "Copied!")
  2. Google Organic Rank
  3. ChatGPT Recommendation (crisp red "Missing" badge vs. green "Cited" badge)
  4. Perplexity Recommendation (crisp red "Missing" badge vs. green "Cited" badge)
  5. Local Competitor Recommended Instead (bold callout)

3. SECTION B: INTERACTIVE MISSED-CALL & VOICEMAIL LEAK CALCULATOR
- 2-column layout (Left: interactive range sliders with numeric inputs; Right: live financial impact card).
- Sliders pre-populated from `tool1_gapAudit.benchmarks`:
  - Average Job / Customer Value ($)
  - Monthly Inbound Calls / Inquiries
  - Estimated Missed / Unanswered Call Rate (%)
  - Typical Close Rate When Answered (%)
- Live calculated outputs (tabular-nums, zero lag):
  - Missed Calls / Inquiries per Month
  - Monthly Revenue Leaking to Voicemail & Competitors
  - Annual Revenue Leak (prominent hero metric)
  - Conservative Annual Recovery (if Clockout captures just 35% of missed inquiries automatically)

4. SECTION C: LIVE MISSED-CALL TEXT-BACK SIMULATOR
- Realistic mobile iPhone SMS preview frame showing an incoming missed call from a local 815 number, followed 15 seconds later by an automatic, human-sounding text-back pre-loaded from `tool1_gapAudit.missedCallSmsTemplate` (dynamically replacing `{{businessName}}` and `{{city}}`).
- Provide 3 clickable "Simulate Local Customer Reply" buttons (e.g., Urgent Need, Price/Estimate Question, Scheduling Request) so the owner watches the interactive triage conversation qualify the lead cleanly and output a "Clean Dispatch Alert Ready for Owner" card.

5. SECTION D: THE CLOCKOUT CONVERSION FOOTER
- Clean, grounded dark-slate banner pulling from `clockoutBridge` (`ctaTitle`, `ctaBody`, `ctaButtonText`, `agencyUrl`, `pilotPriceLabel`, `fullBuildPriceLabel`). Zero hype, zero fake urgency timers.

TECHNICAL CONSTRAINTS:
- 100% client-side React + TypeScript + Tailwind CSS + Lucide icons. $0 API cost to run.
- Flawless mobile responsiveness at 375px width so an owner can verify the gap on their phone in 10 seconds.
```
