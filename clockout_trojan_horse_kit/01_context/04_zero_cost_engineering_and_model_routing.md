Load for: zero cost stack, vision models, Gemini free tier, API pricing, budget, privacy rules, Web Speech API

# Zero-Cost Engineering & Smart Model Routing Guide (December 2026)

## 1. Do You Need Paid Vision Models? (The Honest Answer)

**No.** You do not need to spend money on paid vision APIs to build jaw-dropping demos that close Rockford clients.

### Cost Breakdown Across All 5 Trojan Horse Tools

| Tool | Default Execution Mode | Monthly API Cost | Optional AI Upgrade |
| :--- | :--- | :---: | :--- |
| **Tool #1: 10-Sec Gap Audit** | Pure React/TypeScript math + pre-researched JSON audit rows + interactive SMS simulator | **$0.00** | None needed (run 5 manual checks on ChatGPT/Perplexity free web versions during prospect prep) |
| **Tool #2: Snap-a-Scope Estimator** | Pure client-side photo preview (base64 in browser) + deterministic pricing matrix (`baseMin * multiplier`) + printable Job Brief | **$0.00** | Optional `.env` toggle to call `gemini-3.1-flash-lite` on Google AI Studio Free Tier for automatic visual inspection notes |
| **Tool #3: Zero-Phone-Tag Matchmaker** | Deterministic JSON rule-scoring engine + interactive checklist + Staff Handoff Ticket | **$0.00** | None needed (0ms latency, 100% deterministic, zero hallucination risk) |
| **Tool #4: Dead-Quote Wake-Up Studio** | Human-written local framework engine dynamically injecting lead job details + proof points + Banned-Word Firewall | **$0.00** | Optional "Refine with AI" button using `gemini-3.1-flash-lite` |
| **Tool #5: Voice-to-Proposal Dispatcher** | Browser-native **Web Speech API** (`window.SpeechRecognition`) + TypeScript heuristic parser + `@media print` 1-page PDF | **$0.00** | Optional `.env` toggle to pass transcript to `gemini-3.1-flash-lite` for richer structured JSON extraction |

---

## 2. Verified December 2026 Free-Tier & Ultra-Low-Cost API Rates

Modern lightweight models are **natively multimodal** (text + images + audio in one cheap tier—vision is no longer an expensive separate tier).

### Google AI Studio Free Tier (No Credit Card Required)
- Go to `https://aistudio.google.com` -> Click **Get API key** -> No billing account required.
- **Free-tier eligible multimodal models (as of late 2026):**
  - `gemini-3.1-flash-lite` — Fastest, cheapest lightweight extraction & vision model.
  - `gemini-3.5-flash-lite` — Strong structured extraction and classification.
  - `gemini-3.8-flash` — Strong all-around reasoning + vision + text.
  - `gemini-4-hydrogen` — Free-tier eligible Gemini 4 model for higher reasoning demos.
- **No surprise bills:** On an unbilled free-tier project, if you hit rate limits (per-minute or daily request caps), the API simply returns HTTP `429` rather than charging a card.

### Paid Tier Rates (When a Client Pays You to Go Live)
Once you close a paying client ($995+ pilot or $2,995+ build), upgrade their dedicated project to a paid billing account (minimum $5 prepay on Google AI Studio):
- **`gemini-3.1-flash-lite`:** ~$0.25 / 1M input tokens | ~$1.50 / 1M output tokens
- **`gemini-3.5-flash-lite`:** ~$0.30 / 1M input tokens | ~$2.50 / 1M output tokens
- **`gemini-3.8-flash`:** ~$0.75 / 1M input | ~$3.75 / 1M output (rising to $1.50 / $7.50 starting Jan 1, 2027)
- **What this means in real dollars:** A $5 prepaid balance powers **thousands** of client estimates, voice summaries, and follow-up drafts.

---

## 3. CRITICAL Data-Privacy & Security Rule

1. **Free Tier = Demos & Synthetic Sample Data ONLY.** On Google AI Studio's free tier, submitted prompts/images may be used by Google to improve its products. That is completely fine for your synthetic demo links and sales Looms.
2. **Paid Tier = Live Client Production.** Before any real Rockford business connects live customer photos, client emails, or customer phone numbers, move them to a **paid API tier** (where API payloads are not used for model training) and route API calls through a lightweight serverless backend/Edge Function rather than exposing API keys in client-side browser JavaScript.
3. **Regulated Verticals:** Never send medical/PHI, legal secrets, tax SSNs, or children's data to any unverified browser demo—keep all demos strictly on public/administrative workflows.

---

## 4. $0 Hosting & Deployment Stack for Prospect Demos

- **Build:** Lovable (free/starter) or Codex CLI / VS Code locally (React + Vite + TypeScript + Tailwind CSS + Lucide Icons).
- **Host:** Push one clean GitHub repo per Master Tool -> Deploy on **Vercel Free Tier** or **Netlify Free Tier** (or use Lovable preview links).
- **Fast Multi-Prospect URL Strategy:** Instead of deploying 20 separate apps, you can even store multiple prospect JSON files inside `/src/configs/<slug>.json` and read `?client=shawcraft` from the URL query parameter! One single free Vercel deployment can serve 50 custom-branded Rockford prospect links (`https://demos.clockout.us/?client=ldr`, `?client=shawcraft`, `?client=rbg`).
