# AGENTS.md

> **New AI agent starting here? Read `HANDOFF.md` first.** It records project state as of 2026-12-15 (Top 10 enrichment complete; tools not yet built), exact next steps, hard rules, open caveats, and research notes.

## Repo at a glance
- GitHub: private repo `donovinsims/clockout-trojan-horse-playbook-and-prompts-v2`, branch `main`. Commit kit changes and push; rebuild the zip whenever kit content changes.
- Markdown-only go-to-market kit for Clockout: no application code, package manifest, build, lint, or test suite. Do not invent npm/test commands.
- Source of truth is `clockout_trojan_horse_kit/`. The root `clockout_trojan_horse_playbook_and_prompts-v2.zip` is a packaged copy of the 35 kit Markdown files (verified byte-identical on 2026-12-15); rebuild or flag it as stale whenever kit content changes.
- Start with `clockout_trojan_horse_kit/CLAUDE.md` (operating manual + context router), then `clockout_trojan_horse_kit/README.md`. Every content doc starts with a `Load for:` trigger line; load only the docs matching the task and preserve that first line when adding or editing docs. Paths below beginning `01_context/`, `02_businesses/`, `03_tools_and_master_prompts/`, or `04_execution_playbooks/` live inside `clockout_trojan_horse_kit/`.

## Operating rules
- Market: owner-led local businesses in Winnebago County, IL (Rockford, Roscoe, Rockton, Machesney Park, Loves Park). Write founder-to-founder in plain English and sell operational outcomes, never "AI agents" or technical jargon.
- Voice Firewall: never use "just checking in", "circling back", "hope this finds you well", "touching base", "leverage", "synergy", "unlock your potential", "revolutionize", "game-changer", or "supercharge".
- Offer ladder: free branded 2–4 hour demo ("the 1% front-end") → free 15-minute Bottleneck Audit → **$995 Blueprint / 30-Day Pilot** → **$2,995+ Connected System**. `01_context/02_clockout_business_profile.md` also lists a $500–$995 pilot range, a $1,000–$2,500/mo expansion retainer, and is the source for offer details; $995 is the headline anchor used everywhere else.
- Engineering is $0-first: deterministic browser/client-side logic for math, matching, validation, voice capture (Web Speech API), and print-to-PDF. Optional AI uses lightweight Gemini via `VITE_GEMINI_API_KEY` and must silently fall back to local logic when the key is absent or a call fails.
- Privacy: free-tier AI is for synthetic demo data only. Never send live client data, customer PII, or regulated records through a free tier. Production requires a paid API tier and a server-side proxy; do not expose API keys in browser code.
- Regulated verticals (medical, dental, chiropractic, PT, vet, legal, CPA/tax, financial, insurance, childcare/daycare, security): set `meta.regulatedMode: true` and allow non-sensitive administrative workflows only. Never collect PHI, legal or financial secrets, minor-child data, or security credentials.
- Human approval gate: draft and copy only. Nothing sends externally without explicit human approval; keep Tool #4's `[ ] Approve for Send` gate intact.

## Prospects and tools
- Portfolio: 96 prospects (66 public-evidence fits, 30 verify-before-outreach, 10 Top Priorities). The 10 Top Priority dossiers in `02_businesses/top_10_priorities/` were enrichment-verified on 2026-12-15 (owner/decision-maker names, verified socials, sourced proof points and verification logs added); direct owner emails remain mostly unverified. The other 86 rows still lack verified owner names/direct contacts, and only 2 social links are verified across the underlying 96-row spreadsheet. Run `04_execution_playbooks/01_owner_enrichment_sop.md` before customizing a demo or recording a Loom.
- Never fabricate owner names, reviews/proof points, AI-search rankings, or competitor recommendations. Use verified public evidence or explicit placeholders (for example `[RUN LIVE CHECK BEFORE SENDING]`).
- Hold #10 **A Drop Above Plumbing** (`02_businesses/top_10_priorities/10_a_drop_above_plumbing_VERIFY_FIRST.md`) until its direct owner contact and fit are confirmed; its Loves Park local base (7401 Edward Dr Unit 1), IL license #055-045511, BBB accreditation (since 9/23/2026, A rating) and BBB principal contact (Michael "Mike" Turney, Manager) were verified on 2026-12-15, but a direct owner email/LinkedIn URL was not found.
- The 5 tools are blueprint + Master Prompt docs, not implemented apps: #1 Gap Audit, #2 Snap-a-Scope, #3 Matchmaker, #4 Dead-Quote Studio, #5 Voice-to-Proposal. Shared config schema, design rules, and JSON hydrator prompt: `03_tools_and_master_prompts/00_tools_architecture_and_reusability_guide.md`. Tool prompts expect all business specifics in `/src/config/client.config.json`.
- Respect the launch order: build one tool (Tool #2 or #5), enrich Wave 1 (**LDR Cleaning & Restoration**, **ShawCraft Sign Co.**, **RBG Janitorial**), and ship it to at least 5 verified owners before building the next tool. Track work in `04_execution_playbooks/04_7_day_execution_sprint_and_logs.md`; `activity_log` and `review_log` are append-only.

## Gotchas
- The source workbook `clockout_local_prospect_qualification_2026-12-14_reconstructed.xlsx` is not in this repo; prospect data exists only as Markdown summaries. Do not claim to have checked the raw spreadsheet.
- Model names, free-tier terms, and API prices in `01_context/04_zero_cost_engineering_and_model_routing.md` are dated December 2026. Re-verify them before production use or a client commitment.
