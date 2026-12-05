# Architecture

Docket is built in four layers, separated by how much we trust each one.

```
 tenant (voice / photo / text)        landlord actions        cron jobs
              │                              │                     │
              ▼                              ▼                     ▼
   ┌─────────────────────┐        ┌──────────────────────────────────────┐
   │ AI extraction        │ facts  │ appendEvent()  (the only write path) │
   │ Gemini, ElevenLabs   ├───────►│ hash-chained case_events             │
   └─────────────────────┘        └──────────────┬───────────────────────┘
                                                 │ replay
                                                 ▼
                                  ┌──────────────────────────────┐
                                  │ project(events, {now, law})   │
                                  │ pure, deterministic engine    │
                                  └──────────────┬───────────────┘
                                                 ▼
                         case state · obligations · deadlines · revision diff
                                                 │
                     ┌───────────────────────────┼────────────────────────┐
                     ▼                           ▼                        ▼
               tenant / landlord UI     escalation letters + PDF   Solana Merkle anchor
```

## 1. Event-sourced cases

A case is an append-only log in `case_events`. Nothing is stored as "current state". Every write goes through `src/lib/cases/service.ts#appendEvent`, which appends the event, replays the log, diffs the new state against the old, and stores the result in `case_revisions`.

Each event is hash-chained to the one before it (SHA-256 over the previous hash plus the canonical JSON of the event), so editing history means recomputing every hash after it.

## 2. The deterministic engine (`src/lib/engine/`)

`project(events, { now, law, landlordType })` returns the case state. It does no I/O, makes no model calls and never reads the clock: "now" is passed in. That keeps it fully unit-testable and lets the demo time-travel.

| File | Role |
|---|---|
| `beliefs.ts` | Facts come from sources with different reliability (an official record outranks a tenant report). The latest assertion per source wins; disagreements become visible **conflicts** rather than averages; severity conflicts resolve safety-first. |
| `rules.ts` | Facts plus events become obligations. Each records its `basis` (the facts it rests on). |
| `diff.ts` | Uses that basis to explain *why* an obligation appeared or was dropped, e.g. "no longer the landlord's duty, because *whether the landlord supplied the appliance* changed to no". |
| `law.ts` / `sources.ts` | Every legal number and commencement date, each tied to a verified official source (legislation.gov.uk, gov.uk, justice.gov.uk). See [LEGAL_SOURCES.md](LEGAL_SOURCES.md). |
| `working-days.ts` | England & Wales bank holidays and Europe/London day boundaries, including the days the clocks change. |

Only a fixed period in legislation is labelled a **legal deadline**. For duties that only say "within a reasonable time", Docket's estimate is shown as a **target**.

Recurring compliance duties (gas safety record, EICR, copies to the tenant) live in `src/lib/compliance/`.

## 3. The AI boundary (`src/lib/ai/`)

Gemini only *extracts facts*, recorded as `FACT_ASSERTED` events with a source (`ai_text`, `ai_vision`, `tenant`) and that source's reliability. It never decides a duty or a deadline. Output is validated with zod.

- The free tier allows 5 requests per minute per model, so `generateStructured` retries and then falls back through a chain of models.
- Prompt changes are gated by `npm run eval:intake`: 14 real reports in 5 languages, currently 14/14.
- Photo checks: metadata, AI-generation markers, reuse detection, and a visual check that reopens a repair if the "after" photo shows the problem is still there.
- Escalation letters are templated from engine output (`src/lib/escalation/`). Gemini only polishes and translates the wording.

## 4. Integrations

- **Tiger Data (TimescaleDB):** `case_events` and `case_revisions` are hypertables. Migrations are in `db/migrations/`.
- **ElevenLabs:** a voice intake agent with browser-side tools that create the case directly, Scribe for voice notes, and cached TTS. Every paid call goes through a budget guard (credit reserve, daily cap, kill switch).
- **Solana (devnet):** evidence hashes and case-log heads are rolled into a Merkle root (pairs hashed in sorted order, so a proof is just a list of sibling hashes) and written as a memo. `/verify` checks any file against the chain, and `/proof` shows anchored compliance records.
- **Vercel cron** (`vercel.json`): daily recompute of case clocks (`/api/tick`), anchoring (`/api/anchor`) and a law-freshness check (`/api/law/check`).

## Time travel

All "now" comes from `getNow()` (`src/lib/db/settings.ts`), which applies a demo clock offset. Law commencement dates can be overridden too. `/demo` drives both, so you can watch a case cross a deadline, or see a heating case gain statutory deadlines when Awaab's Law Phase 2 commences.

## Testing

`npm test` runs Vitest over the engine (scenario tests for each legal rule), working days, compliance duties and the Merkle proofs. `npm run typecheck` runs `tsc` against Next's generated route types.
