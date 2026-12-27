# HaqSe

An assistant for Indian gig workers. It turns payout screenshots and fuel bills into a ledger, shows what the worker really earned per hour, checks which welfare schemes they may qualify for, and drafts grievance letters.

I built it in one day at PromptWars Chandigarh (17 October 2026), a hackathon run by Hack2Skill with Google for Developers. It finished in the top 10 and qualified for the final round. An earlier draft of the same entry is in [GigCompanion](https://github.com/Pratiyushhh/GigCompanion).

**Status:** there is no hosted demo at the moment. The app runs locally. The AI features need your own Anthropic API key; the ledger maths, scheme matching and order calculator work without one.

## Screenshots

| Ledger | Scheme check | Order calculator |
|---|---|---|
| <img src="docs/ledger.png" width="250" alt="Ledger showing Rs 3,140 kept, a real rate of Rs 51 an hour, a below-minimum-wage warning and a flagged Rs 400 quality penalty"> | <img src="docs/schemes.png" width="250" alt="Scheme check showing 10 schemes that match the worker's details"> | <img src="docs/order.png" width="250" alt="Order calculator showing that an Rs 85 order leaves Rs 38 after petrol and rain costs"> |

The figures come from the made-up payouts and fuel bill in [`samples/`](samples/). I loaded them directly for these shots, without the photo-reading step. No AI output appears in the screenshots.

## What it does

| Screen | Purpose | Code |
|---|---|---|
| Hisaab | Payout photo to ledger, real hourly rate, minimum-wage comparison, unusual deductions, income summary | [`Ledger.tsx`](src/features/Ledger.tsx) |
| Saathi | Chat in 10 languages, answered from the worker's own ledger | [`Saathi.tsx`](src/features/Saathi.tsx) |
| Haq | Eligibility for 12 welfare schemes, each with its official link | [`Schemes.tsx`](src/features/Schemes.tsx) |
| Likho | Grievance letters that cite the recorded payouts | [`Grievance.tsx`](src/features/Grievance.tsx) |
| Kaagaz | Document reading, with expiry warnings | [`Documents.tsx`](src/features/Documents.tsx) |
| Safety | Live weather, heat warnings, an SOS message, and "should I take this order?" | [`Safety.tsx`](src/features/Safety.tsx) |

## The design rule: AI explains, code decides

A wrong earnings figure could cost a worker a dispute, so the model never calculates one. It reads photos and writes explanations. Ordinary functions do the rest:

- `computeTotals()` works out earnings and the hourly rate.
- `detectAnomalies()` flags a deduction that is new, or more than two standard deviations above its own history. Statutory deductions such as TDS are skipped.
- `filterEligible()` decides scheme eligibility. The model may only rank and explain schemes that already passed, and the app filters its reply against that list again.
- `decideOrder()` works out what an order pays after petrol and rain.

The model can still misread a photo, so the worker checks the amounts, trips and hours before a payout is saved.

## How it's built

```
Browser (React 18, TypeScript)      profile, ledger and letters in localStorage
   |
   v
/api/ai  (one serverless function)  holds the API key, caps input length, caches repeat calls
   |
   v
Anthropic Messages API              Haiku 5.5 for five actions, Sonnet 5.5 for two
```

Weather comes from Open-Meteo, which needs no key. Text read from images or typed by the user is wrapped in `<untrusted_data>` tags, and the prompts tell the model to treat it as data and not as instructions. [GENAI.md](GENAI.md) explains the model choice for each action.

## Run it

```bash
npm install
cp .env.example .env    # add ANTHROPIC_API_KEY to use the AI features
npm run dev
```

```bash
npm test                # 39 unit tests
npm run typecheck
npm run build
```

The tests cover the calculations, the eligibility rules and the state and wage data. They don't cover the AI replies or the screens.

## Limits

- Photos and chat text go to Anthropic's API for processing. Saved records stay in the browser, so clearing it deletes them.
- Document numbers are masked because the prompt asks for it. No code enforces the masking yet.
- `/api/ai` has no rate limit. Add one, and a spending cap on the key, before hosting it publicly.
- Scheme details and minimum wages are a snapshot from October 2026. Confirm them at a Common Service Centre before relying on them.
- Voice input was unreliable across devices, so I removed it.

## If I took it further

I would enforce masking in code, add a rate limit, and test photo reading properly against real payout screens. The sample images in this repo are synthetic.
