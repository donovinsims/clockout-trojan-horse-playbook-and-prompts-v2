Load for: Tool 4, Dead-Quote Wake-Up Studio, quote follow-up, pre-appointment nurture, human approval gate, Master Prompt 4

# Tool #4: The "Dead-Quote Wake-Up & Pre-Nurture" Studio

## 1. Strategic Purpose & Psychology

Over **36.5% of your 96 leads** explicitly need quote follow-up, appointment reminders, waitlist backfill, or seasonal reactivation. Most local owners spend money trying to buy *new* leads while ignoring **$20,000–$50,000+ of already-quoted prospects sitting cold in their inbox**.

Why don't they use ChatGPT to follow up? Because raw ChatGPT writes cringey, robotic spam (*"Just checking in! Hope your week is going amazing!"*) that embarrasses reputable local owners in small towns like Roscoe and Rockton.

**The Dead-Quote Wake-Up Studio** solves both problems simultaneously:
1. **Anti-Slop Copy Engine:** Uses battle-tested, human-written local service frameworks that weave in the exact job quoted, days elapsed, customer objection/notes, and the business's real local proof points—enforcing a live **Banned-Word Firewall** (0 banned phrases verified).
2. **Pre-Appointment Trust Brief:** Generates a warm 24-hour pre-visit message confirming arrival window and setting clear expectations—slashing no-shows and warming buyers before the walkthrough.
3. **Mandatory Human Approval Gate:** Every single message card features an editable box and a **[ ] Approve for Send** toggle so the owner sees firsthand that **nothing ever leaves their business without their explicit sign-off**.

## 2. Technical Architecture & Cost

- **Default Mode ($0.00):** Runs 100% client-side using smart dynamic TypeScript template composition + real-time regex firewall checking against `branding.bannedPhrases`.
- **Optional AI Polish Mode:** If `VITE_GEMINI_API_KEY` is provided in `.env`, reveals a "Polish Tone with AI" button calling `gemini-3.1-flash-lite` constrained strictly to the client's voice JSON and banned-phrases list.

## 3. Best Targets From Your 96-Lead Spreadsheet

- **Top 10 Priorities:** **A Drop Above Plumbing** (estimate follow-up), **RBG Janitorial** (post-walkthrough commercial quote follow-up & contract check-ins), **StraightLine Moving** (quote follow-up & pre-move reminders), **Fatt Cat Cafe** (event inquiry follow-up).
- **High-Fit Screening Leads:** **Nason's Landscaping**, **NAB Property Services**, **Kingsway Cleaning Services**, **Rocky's Pest Control**, **Cross Country Construction**, **Ritual Massage & Bodywork** (cancellation waitlist), **Pilates by Frankie**, **Spectrum Insurance Agency** (non-sensitive renewals), **Jennifer Berry - Gambino Realtors**, **Monroe Homes**.

---

## 5. Master Prompt for Lovable / Codex (Copy & Paste)

```text
ROLE & QUALITY BAR:
You are a senior product engineer building an internal local-business operator's workstation called the "Dead-Quote Wake-Up & Pre-Nurture Studio", dynamically branded via `/src/config/client.config.json`. Aesthetic: crisp, no-nonsense B2B operations desk—clean light mode (`#FFFFFF` cards on `#F8FAFC`), 1px `#E2E8F0` borders, left input rail + spacious right approval workspace, Inter/Geist typography, zero flashy widgets or purple AI styling.

ANTI-SLOP VOICE FIREWALL (CORE DIFFERENTIATOR):
- Read `branding.toneOfVoice`, `branding.bannedPhrases`, and `tool4_deadQuote.proofPoints` from `/src/config/client.config.json`.
- Build a live **Slop-Check Firewall** function that scans every generated/edited message in real time against `branding.bannedPhrases` (case-insensitive). Display a crisp green "Voice Firewall: 0 Banned Phrases" badge if clean, or highlight the exact offending phrase in amber if someone types it.
- Default Mode ($0 API cost): Generate all 4 cadence touches + Pre-Appointment Trust Brief deterministically using authentic, plain-English, founder-to-customer local service frameworks that seamlessly weave in Customer First Name, Specific Job Summary, Quote Amount, Days Elapsed, Context/Objection Notes, and `proofPoints`. Never output "just checking in", "circling back", or "hope this finds you well".
- Optional AI Polish Mode: If `import.meta.env.VITE_GEMINI_API_KEY` is set, display a secondary "AI Tone Polish" button per message calling `gemini-3.1-flash-lite` constrained strictly to `toneOfVoice` and `bannedPhrases`. If no key is set, hide or gracefully omit the button so the app runs cleanly at $0.

CORE 2-COLUMN WORKSPACE LAYOUT:

1. LEFT PANEL — STALLED QUOTE INPUTS
- Prominent 1-click **"Load Real Example"** button cycling through `tool4_deadQuote.sampleLeads`.
- Clean structured inputs:
  - Customer First & Last Name
  - Specific Job / Project Quoted (e.g., "Basement water extraction & drying")
  - Quote Amount ($)
  - Days Since Quote Sent (slider 2 to 60 days)
  - Channel Toggle: `[ SMS (Conversational, <280 chars) ]` | `[ Plain-Text Email ]`
  - Context / Objection Notes (quick-fill chips: "Comparing other bids", "Checking with spouse/partner", "Ghosted after walkthrough", "Waiting on budget/timing" + free text input)
- Live mini-stat card showing: "1 Recovered Quote = {{quoteAmount}} Back in Revenue".

2. RIGHT PANEL — GENERATED SEQUENCES + HUMAN APPROVAL GATE
- Top Approval Status Bar: Shows live counter **"X of 4 Messages Approved"** + "Approve All Clean Messages" button + "Copy All Approved Messages" button.
- **Tab 1: 4-Touch Dead-Quote Wake-Up Cadence**
  - Touch 1 (Day +2): *No-Pressure Clarification* — References one specific detail of their job and addresses their noted hesitation plainly.
  - Touch 2 (Day +5): *Local Proof & Risk Reversal* — Naturally weaves in 1 real proof point from `tool4_deadQuote.proofPoints` without sounding salesy.
  - Touch 3 (Day +10): *Helpful Scope / Phased Option* — Offers a quick 2-minute answer or smaller starting option to lower friction.
  - Touch 4 (Day +18): *Polite Close-the-File* — Classic respectful "should I close your file for now?" breakup message (highest reply rate in local service).
- **Tab 2: Pre-Appointment Trust Brief (24-Hour No-Show Killer)**
  - Generates a crisp SMS + Email sent 24 hours before a scheduled estimate or walkthrough: confirms arrival window, names who is showing up, lists 1–2 quick prep notes, and lowers buyer anxiety.
- **MANDATORY HUMAN APPROVAL GATE ON EVERY CARD:**
  - Inline editable textarea (with live character counter in SMS mode)
  - Live "Voice Firewall" badge (green if 0 banned phrases)
  - Tactile **[ ] Approve for Send** toggle switch (highlights card border cleanly in green when approved)
  - 1-click **"Copy Message"** button with "Copied!" feedback.

3. BOTTOM CLOCKOUT BRIDGE BANNER
- Render `clockoutBridge` explaining clearly how Clockout wires this exact sequence into their CRM/inbox with 1-click SMS/Slack owner approval so stalled quotes recover revenue automatically.
```
