# Docket

**Every rental repair, on the clock and on the record.**

IKU Hack 2026, Wise "Max Ease" track.

Docket is a two-sided record for UK rental repairs. A tenant reports a problem in seconds, by voice in any language or by photo. Docket works out the landlord's legal duty and deadline, shows both sides the same clock, keeps tamper-evident evidence anchored on Solana, and drafts the escalation letter if a deadline is missed.

🏆 **Best Use of Solana** and **incident.io track: Most Adaptable** at IKU Hack 2026 (KCL × Imperial × UCL Women in STEM hackathon)

**[Live demo →](https://docket-ten-flax.vercel.app)** · [Architecture](docs/ARCHITECTURE.md) · [Legal sources](docs/LEGAL_SOURCES.md) · [Project story](docs/PROJECT_STORY.md)

<!-- TODO: add a screenshot or GIF of the tenant → landlord flow here -->

---

## Why

In 2020, two-year-old Awaab Ishak died from prolonged exposure to mould in a flat his family had reported again and again. **Awaab's Law** now puts legal time limits on social landlords for fixing serious hazards. But tenants don't know their landlord's deadline, landlords track repairs in spreadsheets, and the evidence is scattered across phone calls and camera rolls, so neither side can prove anything later.

Docket closes that gap. It is free for tenants, and landlords would pay for it because provable compliance is worth real money to them.

## What it does

- **Report in seconds:** a voice agent (ElevenLabs) in any language, or a photo plus text. Gemini extracts the facts.
- **Works out the law:** a deterministic rules engine maps facts to duties under the Landlord and Tenant Act 1985 and Awaab's Law, each with a cited official source.
- **Holds both sides to account:** landlord deadlines (acknowledge, access, investigate, fix) and tenant duties (allow access, don't refuse reasonable works).
- **Tamper-evident evidence:** every case is a hash-chained event log; evidence hashes and log heads are rolled into a Merkle root and written to Solana devnet. Anyone can check a file at `/verify`.
- **Escalation:** if a legal deadline is missed, Docket drafts a pre-action letter and a PDF evidence bundle.
- **Landlord dashboard:** repairs nearest a breach, recurring certificates (gas safety, EICR), and an interactive graph of the law behind every duty.

## Engineering highlights

- **Event-sourced cases.** No mutable "current state": a case is an append-only log, every write goes through one function, and state is re-derived by replaying it.
- **A pure, deterministic legal engine.** `project(events, { now, law })` → case state. It does no I/O and makes no model calls, so it is fully unit-tested and supports time travel (the demo can fast-forward the clock or switch on a law's commencement date).
- **A strict AI boundary.** The LLM only *extracts facts*, each tagged with its source and reliability. It never decides a duty or a date. Prompt changes are gated by an eval set of 14 real reports in 5 languages (14/14).
- **Explainable conclusions.** Every obligation records the facts it rests on, so when a fact changes the UI can say *why* a duty appeared or disappeared.
- **Legal honesty.** Only fixed periods in legislation are called "legal deadlines"; Docket's own estimates for "reasonable time" duties are labelled as targets. Every number traces to legislation.gov.uk or gov.uk.

More in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack

Next.js 16 (App Router, Cache Components) · TypeScript · zod · Postgres / TimescaleDB on Tiger Data · Gemini · ElevenLabs Agents, Scribe & TTS · Solana (devnet) · Vitest · Vercel

## Team

Built in a weekend by a team of two, splitting the product by feature slice:

**Tara Kasayapanand** ([@tara-kas](https://github.com/tara-kas))
- Initial architecture and scaffold: event-sourced case model, legal engine, database schema
- Tenant reporting: Gemini intake with model fallback and the multilingual eval set
- ElevenLabs voice agent: browser tools, transcripts as evidence, voice notes, language switching
- Photo authenticity checks and the AI check that reopens a repair when the "after" photo shows it isn't fixed
- Solana anchoring of compliance records and the `/proof` page; verified the legal rules against official sources

**Sofiya Flenova** ([@fifictional](https://github.com/fifictional))
- Landlord dashboard: repairs, recurring certificates and proof sections
- Interactive legal knowledge graph with a citation panel for every rule
- Recurring compliance duties (gas safety, EICR) with scheduled Solana anchoring
- Background recompute and daily law-freshness checks (Vercel cron)
- Belief timeline on the case page, translated escalation letters, demo sign-in
- Tenant case page layout, logo animation and brand polish

## Run it locally

```bash
npm install && cp .env.example .env.local   # add Gemini / ElevenLabs keys
npm run db:up && npm run db:migrate && npm run db:seed
npm run dev
npm test                                    # engine + Merkle unit tests
```

Full setup, including Tiger Cloud, ElevenLabs and the Solana devnet keypair, is in [docs/SETUP.md](docs/SETUP.md). A walkthrough script is in [docs/DEMO.md](docs/DEMO.md).

---

*England only. Docket gives legal information, not legal advice.*
