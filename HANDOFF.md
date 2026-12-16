# HANDOFF.md — Clockout Project State (updated 2026-12-15)

**Read this first.** It tells a new AI agent exactly what is done, what is not done, and where to start.
Source of truth for rules and content is `clockout_trojan_horse_kit/`; this file is the session handoff.

---

## 1. First 5 Minutes (read in this order)

1. `AGENTS.md` (repo root) — rules and gotchas summary.
2. `clockout_trojan_horse_kit/CLAUDE.md` — operating manual + `Load for:` context router.
3. `clockout_trojan_horse_kit/README.md` — folder map and "How to Start Today".
4. `clockout_trojan_horse_kit/04_execution_playbooks/04_7_day_execution_sprint_and_logs.md` — the 7-day launch plan and append-only logs.
5. Then load only the docs the task needs. For the first build task: `03_tools_and_master_prompts/00_tools_architecture_and_reusability_guide.md` plus `tool_02_snap_a_scope_estimator.md` OR `tool_05_voice_to_proposal_dispatcher.md`.

---

## 2. Where the Project Stands

### Done (2026-12-15)

- **Enrichment pass on all 10 Top Priority dossiers** in `clockout_trojan_horse_kit/02_businesses/top_10_priorities/`. Each dossier now has:
  - Section 1 added fields: `Owner / Decision-Maker`, `Direct Contact Channels`, `Additional Verified Details`, `Verified Social Profiles`
  - Section 2: `**Verified Local Proof Points / Customer Language:**` with 3 sourced bullets
  - Section 5: first 3 checklist items checked (`[x]`); JSON Hydrator and Loom/logging items intentionally left `[ ]`
  - New `## 7. Verification Log — 2026-12-15` listing what was verified, what could not be verified, and what was not performed
- **Shared docs updated** to note the enrichment (without changing the underlying 96-row spreadsheet stats): `AGENTS.md`, `01_context/01_conversation_context_and_strategy.md`, `02_businesses/00_prospect_portfolio_overview.md`, `04_execution_playbooks/01_owner_enrichment_sop.md`.
- **Zip rebuilt**: `clockout_trojan_horse_playbook_and_prompts-v2.zip` (35 Markdown files, verified identical to `clockout_trojan_horse_kit/`, excluding `.DS_Store`).
- **Git repo:** `https://github.com/donovinsims/clockout-trojan-horse-playbook-and-prompts-v2` (private, branch `main`). Initial commit `235eed9` contains the full kit + this handoff. Keep the repo private — it contains third-party business contact data and prospect research.
- **Pre-edit backup** (temporary, may be cleared by OS): `/private/var/folders/j1/bm9p1j8s5gjd3wp0gvmwdqwr0000gq/T/opencode/clockout_backup_20261215_202854`.

### Not done yet (this is the new agent's work)

- No tool has been built. The 5 tools in `03_tools_and_master_prompts/` are blueprint + Master Prompt docs only.
- No `client.config.json` has been hydrated for any prospect.
- No Loom recorded, no outreach sent, no replies logged.
- `activity_log` and `review_log` in `04_7_day_execution_sprint_and_logs.md` contain only template rows.
- The other 86 prospects (in `02_businesses/all_96_by_category/`) are untouched and still lack verified owner names/direct contacts.

---

## 3. Top 10 Dossier Status (as verified 2026-12-15)

| # | Business | Owner / Decision-Maker | Best verified channel | Caveat / next |
| :--- | :--- | :--- | :--- | :--- |
| 1 | LDR Cleaning & Restoration | Heather Roach (President & Owner), Dave Roach (Owner) | 815-874-7066; contact form | No public direct personal email |
| 2 | ShawCraft Sign Co. | Jay Robert Allen (Owner & President) | 815-282-4105; contact form; Facebook | One unverified AI line claimed the business closed; site/Google/BBB show active. Optional phone check is on hold — NOT a blocker |
| 3 | RBG Janitorial | Eva Kretschmar (Owner) | 815-885-8084; contact form; LinkedIn | Google reviews are 6–7 years old; site footer © 2021 |
| 4 | Lincoln Rent-All & Sales | Brad Thomas (Owner, The Blue Book) | Company email `info@lincolnrent-all.com`; 815-633-9322; contact form | Two Rockford locations/Google listings; no direct owner cell/email |
| 5 | Puppy Powers Dog Care & Training | Gina Powers (Founder & CEO) | (815) 245-4686; contact form; Instagram/Facebook | Full hours not published; no public email |
| 6 | Fatt Cat Cafe | Pat Mannino (Owner) with daughter Jennifer Davenport | 1-815-624-2832; `fattcatcafe@charter.net`; Facebook | Google marks listing "Permanently closed"; Facebook shows a Dec 12, 2026 event and site is live — confirm by phone |
| 7 | Possessions Resale, Consignment & Estates | Joan Welsh (Owner) | (815) 399-9190; contact form; Facebook/Instagram/X | Three conflicting addresses (1642 Highcrest Rd / 1642 N Alpine Rd / 1660 N Alpine Rd) — confirm by phone |
| 8 | StraightLine Moving | Timothy "Tim" Stewart (President) | (815) 708-7875; (779) 345-2342; LinkedIn/Instagram | BBB: not accredited, **F rating**, 3 complaints in 3 yrs, 2 unanswered, "Accreditation Revocation" alert. Keep outreach factual |
| 9 | Door to Door Real Estate & PM | Steven Niemczyk (Owner/Designated Broker) | Direct: `steven@door2doorhome.com`, (815) 871-2100; office (815) 559-2100 | Google lists a different office phone: (815) 693-1862 |
| 10 | A Drop Above Plumbing | Michael "Mike" Turney (Manager, BBB principal contact) | Company: 847-461-3236; `adropaboveplumbing@gmail.com` | **Hold — `Verify before outreach`.** Loves Park base, IL license #055-045511, BBB A rating verified; direct owner email/LinkedIn not found |

Each dossier's Section 7 has the source URLs and full caveat text. Cite those, not memory.

---

## 4. Exact Next Steps (per the launch order in AGENTS.md / sprint playbook)

The rule: **ship 1 tool to 5 verified owners before building the second tool.**

1. **Pick ONE first tool: Tool #2 (Snap-a-Scope) or Tool #5 (Voice-to-Proposal).** Read `03_tools_and_master_prompts/00_tools_architecture_and_reusability_guide.md` and the chosen tool file.
2. **Build the master shell at $0 API cost** (client-side deterministic logic; optional `VITE_GEMINI_API_KEY` with silent fallback). Verify mobile 375px, 1-click sample demo, print-to-PDF, zero console errors.
3. **Hydrate Wave 1 configs** (`client.config.json`) for **LDR Cleaning & Restoration**, **ShawCraft Sign Co.**, **RBG Janitorial** using the verified info in their dossiers (owner, phone, proof quotes, services, service area).
4. **Record 3 raw 90-second Looms** using `04_execution_playbooks/02_loom_and_outreach_scripts.md` and the per-dossier Section 4 pitch angle, then send to the owners via the verified channels.
5. **Log every send in `activity_log`** (`04_7_day_execution_sprint_and_logs.md`) — append-only.
6. Then follow the 7-day plan: Wave 2 (Lincoln, Puppy Powers, Fatt Cat + Tool #3), Wave 3 (Possessions, StraightLine, Door to Door), and keep **A Drop Above Plumbing** on hold until a direct owner contact and fit are confirmed.

---

## 5. Hard Rules (do not break)

- **Voice Firewall** — never write: "just checking in", "circling back", "hope this finds you well", "touching base", "leverage", "synergy", "unlock your potential", "revolutionize", "game-changer", "supercharge". Plain English, founder-to-founder, no "AI agents"/jargon to owners.
- **Never fabricate** owner names, emails, phones, reviews, quotes, ratings, rankings, or competitor claims. Use verified public evidence or explicit placeholders such as `[RUN LIVE CHECK BEFORE SENDING]`.
- **Never guess emails.** Label company-inbox channels as company channels, not owner-direct.
- **Human approval gate** — draft and copy only; nothing sends externally without explicit human approval. Keep Tool #4's `[ ] Approve for Send` gate.
- **$0-first engineering** — deterministic browser/client-side logic for math, matching, validation, Web Speech API, print-to-PDF. Gemini optional with silent fallback.
- **Privacy** — free-tier AI is synthetic demo data only. Never send live client data, PII, or regulated records through a free tier; no API keys in browser code.
- **Regulated verticals** — `meta.regulatedMode: true`; non-sensitive administrative workflows only; never PHI, legal/financial secrets, minor-child data, or credentials.
- **Offer ladder** — free branded demo → free 15-min Bottleneck Audit → **$995 Blueprint / 30-Day Pilot** → **$2,995+ Connected System**. `01_context/02_clockout_business_profile.md` is the source for offer details.
- **Preserve doc format** — every content doc starts with its `Load for:` line; do not rename dossier files or change `Qualification Status`; when kit content changes, rebuild the zip and re-verify it matches.
- **Unperformed work stays unperformed** — do not claim a search/AI-visibility check, Loom, or call happened unless it did. A Drop Above's Tool #1 Loom depends on the live check marked `[RUN LIVE CHECK BEFORE SENDING]`.
- **Spreadsheet caveat** — the raw workbook is not in this repo; do not claim to have checked it.

---

## 6. Open Caveats to Carry Forward

1. **ShawCraft** — conflicting unverified closure claim; optional status call on hold, not a blocker.
2. **Fatt Cat** — Google "Permanently closed" vs. active Dec 2026 Facebook post/site.
3. **Possessions** — three address variants across contact page, homepage, Google.
4. **StraightLine** — BBB F rating/complaints/alert alongside strong Google reviews.
5. **Door to Door** — two office phone numbers.
6. **A Drop Above** — verify-first status; live 5-search check not run; direct owner email/LinkedIn not found.
7. **Direct owner emails** — still unverified for most of the 10. Door to Door's Steven Niemczyk and Lincoln's company inbox are the only published emails found; the rest have phone/contact form/social only.

---

## 7. Research Notes from the Prior Session (save time)

- `websearch` failed (402/429). Google web search hit `google.com/sorry`. Brave/Mojeek captcha, DuckDuckGo bot challenge, Bing RSS irrelevant.
- What worked: direct official sites via `fetch`; `https://r.jina.ai/<url>` for Cloudflare-blocked sites (StraightLine, sometimes others); the in-app browser (`tools.browser`) for Google Maps listings/reviews, BBB profiles, and public Facebook pages; `data-cfemail` decode for Cloudflare-protected emails (Lincoln).
- BBB, Yelp, and chamber pages block plain `fetch` (403/Cloudflare); Yelp review text stayed behind CAPTCHA — do not claim Yelp proof points without re-verifying.
- Google Maps search URL pattern: `https://www.google.com/maps/search/?api=1&query=<encoded name + city>`; click the "N reviews" button to open the reviews tab.
- Public Facebook pages render in browser at `https://www.facebook.com/<slug>/`.
- If a directory listing conflicts with the official site, record both and flag the conflict in the dossier instead of picking one silently.

---

## 8. Files Changed in the 2026-12-15 Pass

- `clockout_trojan_horse_kit/02_businesses/top_10_priorities/01_ldr_cleaning_and_restoration.md` … `10_a_drop_above_plumbing_VERIFY_FIRST.md` (all 10)
- `AGENTS.md`
- `clockout_trojan_horse_kit/01_context/01_conversation_context_and_strategy.md`
- `clockout_trojan_horse_kit/02_businesses/00_prospect_portfolio_overview.md`
- `clockout_trojan_horse_kit/04_execution_playbooks/01_owner_enrichment_sop.md`
- `clockout_trojan_horse_playbook_and_prompts-v2.zip` (rebuilt; matches kit)
- `HANDOFF.md` (this file; not inside the zip)
- `.gitignore` (excludes `.DS_Store`) and the initial git commit (`235eed9`), pushed to the private GitHub repo

The other 86 prospect docs in `02_businesses/all_96_by_category/` were not changed.

---

## 9. Start Here

**First action for the new agent:** read `clockout_trojan_horse_kit/03_tools_and_master_prompts/00_tools_architecture_and_reusability_guide.md` and choose **Tool #2 or Tool #5**, then build the master shell. If this workspace is handed over as the zip only, also hand over this `HANDOFF.md`.
