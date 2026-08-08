# Architecture

How [DateO](https://dateoapp.com) handles one incoming message, and why it is
built the way it is. The notes in this repository each cover one decision in
depth; this page is the map they hang off.

The product is closed source. What follows is the shape, not the code.

---

## What it is

A multi-tenant scheduling assistant. A patient messages a clinic on WhatsApp or
Instagram; the system answers, checks real availability, takes payment proof,
books into Google Calendar, and notifies the doctor. Each tenant gets a web
panel with their own agenda, conversations, patients and settings.

Node.js · SQLite · EJS · Google Calendar API · WhatsApp Cloud API · Gemini
Flash Lite · VPS behind Cloudflare.

No agent framework. No vector database. Both are deliberate — see below.

---

## One turn, end to end

```
   inbound message (WhatsApp / Instagram)
                │
     ┌──────────┴──────────┐
     │  intake             │  dedup · debounce · media (image, audio) ·
     │                     │  human-takeover gate · idle gate
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  retrieval (code)   │  deterministic, not semantic:
     │                     │  · patient lookup by phone
     │                     │  · date extractor → real availability for THAT day
     │                     │  · service catalogue, prices, FX rate of the day
     │                     │  · appointment record: confirmed vs missing fields
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  context assembly   │  typed blocks, just-in-time, one turn only:
     │                     │  [TEMPORAL] [CALENDAR] [PATIENT] [FINANCIAL]
     │                     │  [PAYMENT PER SERVICE] [APPOINTMENT RECORD]
     │                     │  never persisted to history
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  LLM                │  phrasing + intent, emits a structured payload
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  decision (code)    │  code decides what is true, validating the payload
     │                     │  against the database: is the slot still free? is
     │                     │  the record complete? is the time in the past?
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  output guard       │  sanitise → 2 judges + deterministic validator
     │                     │  → regenerate once → safe fallback
     └──────────┬──────────┘
                │
     ┌──────────┴──────────┐
     │  commit + side-effects │  book · notify doctor · calendar · receipt ·
     │                        │  audit log
     └────────────────────────┘
```

The two `(code)` boxes are the point of the whole design. The model sits in the
middle of the pipeline, not at the top of it.

---

## Decisions, and why

### The model phrases; the code decides

Early versions let the model emit tags (`[APPOINTMENT_BOOKED|...]`) that the
backend trusted. That works until it does not: a hallucinated slot becomes a
real calendar entry, and a patient shows up to a closed office.

Now the model produces a structured payload and the backend re-derives the
truth from the database before acting. The model never decides that an
appointment is complete, that a slot is free, or that a payment cleared.

Migrated in phases behind a per-tenant flag, not in one cutover — the old and
new engines ran side by side for weeks.

→ [Code decides, the model phrases](notes/01-code-decides-model-phrases.md)

### Just-in-time context blocks, not one big prompt

Dynamic facts are injected as named blocks into the turn, built fresh from the
database each time and never written to conversation history. A stale slot in
history is a slot the model will re-offer three turns later.

Small models weight the latest user turn far above a cached system prompt, so a
rule that loses at position 35 of a system prompt wins when it arrives as
`[CALENDAR]` in the current turn. This is also why the system prompt stopped
growing: new behaviour goes into a block with a trigger condition, not into
another global rule that competes with the other forty.

### Retrieval is deterministic, not semantic

There is no RAG here and that is not an omission.

The corpus is small and structured — a handful of services per tenant with
formal fields — so it fits in context whole. The volatile parts (availability,
the day's exchange rate) change hourly, which is exactly what a vector index is
bad at. And the failure mode is wrong: for *"is Tuesday at 3 free?"* the correct
answer is the exact row, not the most similar one. Top-k by cosine can hand you
last Tuesday, and here that books a phantom appointment.

Availability is fetched only when a date extractor finds a date in the message,
which is structurally the same "retrieve, then generate" step — the index is
just a SQL table and the query is a parsed date.

RAG earns its place when the tenant knowledge base grows into long documents.
At that point the first step is full-text search, not embeddings.

### One output boundary, guarded in enforce

Everything the model writes leaves through a single function. It sanitises
internal blocks and tags, then audits: two LLM judges in parallel plus a
deterministic validator that checks claims against the availability snapshot
the turn was built from.

In `enforce`, a dirty verdict regenerates once with the specific risks fed back
as correction instructions, re-audits, and falls back to a deterministic safe
message if it is still dirty. Infrastructure failures in the validator skip
regeneration and go straight to the fallback — fail closed, never open.

It shipped in `shadow` and ran there until the false positives stopped
accumulating. It runs in `enforce` today.

What it actually catches, from the production log since the flip: of 30 blocked
responses, 20 came back clean after one regeneration and 10 fell through to the
deterministic fallback (8 still dirty, 2 from validator infrastructure errors).

The reasons are the interesting part. The two dominant ones are the model
asserting a date the turn's data does not support, and the model claiming it
performed an action it did not perform — "I've notified the doctor", "I've
marked this as urgent". Offering an unavailable time, leaking internal context
and falsely confirming a booking are all present but rare.

That distribution is the argument for the whole design in one line: even after
the decision moved into code, the model still narrates actions it did not take.
Something downstream has to check, because the generator will keep saying it.

→ [Guarding LLM output](notes/02-guarding-llm-output.md) ·
[Ship it in shadow mode](notes/04-shadow-mode.md)

### Conversations are tested as conversations

The bugs that mattered only existed in sequence: a loop across four turns, a
stale slot re-offered after a cancellation, a greeting that reopened a menu and
cancelled a real appointment. None of them are reachable from a unit test of a
pure function, because extracting the pure function is what hides them.

62 scenario tests drive the real bot against a fake transport and a temporary
database, asserting on what the patient sees and what side effects fired.
981 unit tests cover the deterministic layer underneath. Prompt changes go
through a separate eval harness before merge.

→ [Testing conversations, not messages](notes/03-testing-conversations.md)

### Multi-tenancy is structural

Every table is scoped by tenant and every query takes the scope as an argument,
because the one time it was a convention instead of a constraint, it leaked.
Behaviour differences between tenants are configuration, not branches: pricing,
payment rules, booking windows, which engine version they run.

---

## What this costs

Honest trade-offs, not a list of wins:

- **Two extra API calls per response** for the guard. Latency and spend for
  correctness — worth it here because the failure mode is a real person at a
  closed door, and it would not be worth it for a low-stakes assistant.
- **Deterministic retrieval does not generalise.** It works because the domain
  is narrow. Point this design at open-ended document Q&A and it collapses.
- **No framework means owning the plumbing.** Retries, timeouts, telemetry and
  the test harness are all hand-rolled. That was the right call for control over
  a system that moves money and books people's time, and it is a real cost.
- **Prompt rules still compete.** Blocks reduced this, they did not remove it.
  The system prompt is still long enough that adding a rule means checking what
  it collides with.

## Known gaps

- **No distributed tracing.** Structured logs and per-decision telemetry, but
  no per-call trace view. Fine at this volume, and the first thing I would add
  at ten times the traffic.
- **SQLite on one box.** Correct for the current scale and an obvious ceiling.
- **The guard's judges are the same model family as the generator.** Diversity
  would catch more, at more cost.
- **Long patient history is a sliding window** (30 turns, rehydrated from the
  database within a freshness bound). Anything older is not retrievable during a
  conversation. This is the gap RAG would actually fill.

## A note on numbers

Figures here come from the private repository's history and production logs.
They are what they are: a solo product with real paying users, not a system at
scale. The engineering problems were real; the traffic was not large.

---

**Jose Manuel Avila** · [github.com/jmads1401](https://github.com/jmads1401) ·
[jose.dossantos@dateoapp.com](mailto:jose.dossantos@dateoapp.com)
