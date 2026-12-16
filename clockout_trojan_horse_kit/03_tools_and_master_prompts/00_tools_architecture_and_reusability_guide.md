Load for: tools overview, client.config.json schema, JSON hydrator prompt, Lovable workflow, Codex workflow, UI design standards

# The 5-Tool Modular Architecture & Reusability Guide

## 1. The Core Engineering Rule: Build 5 Shells Once, Swap 1 JSON Forever

Never rebuild an app from scratch for each Rockford prospect. Every single Master Prompt in this folder forces Lovable or Codex to read **100% of business-specific details**—name, city, colors, services, pricing rules, sample transcripts, and Clockout CTA—from one single file:

`/src/config/client.config.json`

### Your 10-Minute Multi-Prospect Workflow
1. **Build the Master Tool ONCE** (2–3 hours) by pasting one of the 5 Master Prompts + the blank schema below into Lovable or Codex.
2. **Enrich a prospect** (5 minutes) — verify owner name, direct email, website services, and 3 real Google reviews.
3. **Hydrate the JSON on demand** (30 seconds) — run the Hydrator Prompt below to produce that business's exact `client.config.json`.
4. **Swap the file & deploy** (2 minutes) — drop the JSON into `/src/config/client.config.json` (or `/src/configs/<slug>.json` routed via `?client=<slug>`) and push to Vercel Free Tier or Lovable Preview.
5. **Record a raw 90-second Loom** showing their brand live on screen and send it directly to the verified owner.

---

## 2. Visual Design Standards ("Agency-Grade, Zero AI Slop")

Every Master Prompt enforces strict visual polish so local business owners perceive **$15,000 custom software** rather than a cheap AI wrapper:
- **Light-mode editorial clarity** (inspired by Stripe & Linear): `#FFFFFF` cards on `#F8FAFC` surfaces, crisp `1px #E2E8F0` borders, generous whitespace.
- **Zero AI clichés:** No glowing purple gradients, no dark neon cyberpunk dashboards, no fake spinning robot icons, no stock corporate buzzwords.
- **Tabular numbers (`tabular-nums`)** on all currency, ROI calculations, and quotes so sliders update smoothly without text jitter.
- **Mobile-first thumb targets:** Owners open cold links on their phones in their trucks between jobs. Every tool must look spotless at `375px` width.
- **Print-to-PDF perfection (`@media print`):** Tools #1, #2, and #5 include clean print CSS so owners can save or print a spotless 1-page PDF with zero browser chrome.

---

## 3. Master `client.config.json` Reference Schema (Blank Blueprint)

When building a tool in Lovable or Codex, include this schema structure so all 5 tools share one unified configuration contract:

```json
{
  "meta": {
    "slug": "business-slug",
    "businessName": "Business Name",
    "ownerFirstName": "Owner First Name",
    "industry": "Industry Name",
    "city": "Rockford, IL",
    "serviceArea": "Rockford, Roscoe, Rockton & Machesney Park",
    "phone": "(815) 555-0100",
    "website": "https://business-website.com",
    "regulatedMode": false,
    "regulatedDisclaimer": "Administrative intake & scheduling helper only — do not enter confidential medical, legal, financial, or minor-child personal records."
  },
  "branding": {
    "primaryHex": "#0F2A44",
    "accentHex": "#D97706",
    "surfaceHex": "#F8FAFC",
    "logoInitials": "BN",
    "logoUrl": "",
    "toneOfVoice": "Direct, grounded, helpful local operator. Plain English, zero corporate jargon.",
    "bannedPhrases": [
      "just checking in",
      "circling back",
      "hope this finds you well",
      "touching base",
      "leverage",
      "synergy",
      "game-changer",
      "revolutionize"
    ]
  },
  "clockoutBridge": {
    "agencyName": "Clockout",
    "agencyUrl": "https://clockout.us",
    "badgeText": "Interactive Proof-of-Concept built for {{businessName}} by Clockout",
    "ctaTitle": "This front-end is 1% of the system.",
    "ctaBody": "Right now this runs standalone. Want Clockout to wire it directly into your phone line, calendar, and CRM so every lead is captured, quoted, and followed up automatically?",
    "ctaButtonText": "Book a 15-Min Bottleneck Walkthrough",
    "pilotPriceLabel": "$995 Custom Blueprint & Setup",
    "fullBuildPriceLabel": "$2,995+ Connected System"
  },
  "tool1_gapAudit": {
    "auditDate": "December 2026",
    "benchmarks": {
      "avgJobValue": 1200,
      "monthlyInboundCalls": 80,
      "missedCallPercent": 30,
      "closeRatePercent": 35
    },
    "aiSearchQueries": [
      {
        "query": "best [service] in [city] IL",
        "googleRank": "#6 on Google",
        "chatgptResult": "Missing",
        "perplexityResult": "Missing",
        "rivalRecommended": "Local Competitor Name"
      }
    ],
    "missedCallSmsTemplate": "Hey, this is {{businessName}} in {{city}} — sorry we missed your call, our team is with a customer right now. What can we help you with? Text back here and we'll get right on it."
  },
  "tool2_snapScope": {
    "headline": "60-Second Photo & Scope Estimator",
    "subheadline": "Upload 1-3 quick photos to get an instant ballpark range and help our team prepare — zero phone tag.",
    "enableVisionApi": false,
    "visionFocusPrompt": "Identify visible scope, material/condition, rough urgency (Standard/Priority/Emergency), and 3 clarifying questions an estimator should ask.",
    "jobTypes": [
      { "id": "job1", "label": "Primary Service Type", "baseMin": 500, "baseMax": 1500, "urgency": "STANDARD" }
    ],
    "sizeMultipliers": [
      { "id": "small", "label": "Small Scope", "multiplier": 1.0 },
      { "id": "medium", "label": "Medium Scope", "multiplier": 1.6 },
      { "id": "large", "label": "Large / Commercial Scope", "multiplier": 2.4 }
    ],
    "qualifyingQuestions": [
      { "id": "q1", "label": "Key Qualifying Question?", "options": ["Option A", "Option B", "Option C"] }
    ],
    "estimateDisclaimer": "Non-binding ballpark range based on submitted details. Final pricing confirmed after inspection."
  },
  "tool3_matchmaker": {
    "headline": "Find the Right Service & Prep Plan in 45 Seconds",
    "subheadline": "Answer 4 quick questions for your exact recommendation and readiness checklist.",
    "questions": [
      {
        "id": "goal",
        "prompt": "What is your main goal?",
        "options": [
          { "value": "opt1", "label": "Goal Option 1" },
          { "value": "opt2", "label": "Goal Option 2" }
        ]
      }
    ],
    "packages": [
      {
        "id": "pkg1",
        "name": "Recommended Starter Package",
        "matchRule": { "goal": "opt1" },
        "priceRange": "$XXX - $XXX",
        "duration": "Expected Duration",
        "whyItFits": "Plain-English explanation of why this fits.",
        "customerChecklist": ["Prep step 1", "Prep step 2", "Prep step 3"]
      }
    ]
  },
  "tool4_deadQuote": {
    "headline": "Dead-Quote Wake-Up & Pre-Appointment Studio",
    "proofPoints": [
      "Real local proof point #1 from their website or reviews",
      "Real local proof point #2",
      "Real local proof point #3"
    ],
    "sampleLeads": [
      {
        "customerName": "Sample Local Customer",
        "jobSummary": "Specific realistic service quoted",
        "quoteAmount": "$1,850",
        "daysSinceQuote": 7,
        "notes": "Waiting to check schedule / comparing quotes"
      }
    ]
  },
  "tool5_voiceDispatch": {
    "headline": "60-Second Voice-to-Proposal & Status Dispatcher",
    "defaultSenderRole": "Owner / Project Lead",
    "standardTerms": "Pricing valid for 14 days. Schedule confirmed upon approval.",
    "sampleTranscript": "Realistic 45-second field walkthrough voice note mentioning client name, Rockford address, scope items, dollar figure, start time, and crew action items."
  }
}
```

---

## 4. The 30-Second On-Demand JSON Hydrator Prompt

Copy-paste this into ChatGPT, Claude, or Codex whenever you are ready to customize a tool for a new prospect from `02_businesses/`:

```text
Read the public business details below for [BUSINESS NAME] in [CITY] ([WEBSITE URL]) along with the observed public evidence and notes I've pasted.

Populate the exact `client.config.json` schema attached with 100% realistic services, local Winnebago County service areas, industry-accurate pricing ranges, realistic sample leads/transcripts, and plain-English local operator copy.

HARD RULES:
1. Zero corporate buzzwords or AI slop ("just checking in", "leverage", "synergy", "unlock").
2. If the business is in a regulated or sensitive vertical (medical, dental, chiro, PT, vet, legal, CPA/tax, financial, insurance, daycare, security), set `regulatedMode: true` and restrict all flows strictly to non-sensitive administrative intake/checklists ONLY.
3. For `tool1_gapAudit.aiSearchQueries`, only insert verified search results I provide (or clearly mark placeholders as `[RUN LIVE CHECK BEFORE SENDING]`). Never fabricate fake competitor rankings.
4. Output valid JSON only, ready to drop straight into `/src/config/client.config.json`.
```
