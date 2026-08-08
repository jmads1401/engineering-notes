# Engineering notes

Write-ups from building and running [DateO](https://dateoapp.com) — a
multi-tenant scheduling assistant that answers WhatsApp messages for clinics and
small businesses, and books appointments in a real calendar.

The product is closed source. These are the parts that generalise: decisions,
the reasoning behind them, and the failures that changed my mind.

*[Léeme en español](README.es.md)* — the notes themselves are in English.

---

**Start here: [Architecture](ARCHITECTURE.md)** — one turn end to end, the
decisions behind it, and what they cost.

## The notes

| | |
|---|---|
| **[Code decides, the model phrases](notes/01-code-decides-model-phrases.md)** | Moving the decision out of the LLM's output and into the backend. The single change that removed the most classes of bug. |
| **[Guarding LLM output](notes/02-guarding-llm-output.md)** | Two judges plus a deterministic validator. Why "ask another LLM if this is OK" does not work, and what does. |
| **[Testing conversations, not messages](notes/03-testing-conversations.md)** | The bugs that only exist in sequence, and why extracting a pure function to test hides them. |
| **[Ship it in shadow mode](notes/04-shadow-mode.md)** | How to deploy a guardrail without finding out in production that it rewrites correct answers. |
| **[Postmortem: a typo that only fired for other people](postmortems/2026-06-26-session-callback-typo.md)** | Two characters. A 5xx on the login path. Latent for weeks because of who was logging in. |

## The system these came from

```
                    WhatsApp / Instagram
                             │
                    ┌────────┴────────┐
                    │  message intake │  debounce · media · dedup
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │  decision layer  (code)     │  availability · booking · state
              └──────────────┬──────────────┘
                             │
              ┌──────────────┴──────────────┐
              │  LLM  (phrasing only)       │
              └──────────────┬──────────────┘
                             │
              ┌──────────────┴──────────────┐
              │  output guard               │  2 judges + state validation
              └──────────────┬──────────────┘
                             │
                    ┌────────┴────────┐
                    │  send + audit   │
                    └─────────────────┘

  alongside: web panel per tenant · Google Calendar sync · payments ·
             reminders · role-based access · encrypted audit log
```

Node.js, SQLite, EJS, Google Calendar API, WhatsApp Cloud API, deployed on a VPS
behind Cloudflare. Multi-tenant from the database up: every table is scoped by
tenant, and getting that wrong once is what taught me to make it structural
rather than a convention.

## Extracted and open-sourced

Two pieces generalised out of the above, with tests and no dependencies:

- **[llm-output-guard](https://github.com/jmads1401/llm-output-guard)** — the output guard from note 02
- **[chat-scenario-harness](https://github.com/jmads1401/chat-scenario-harness)** — the test harness from note 03
- **[appointment-bot-demo](https://github.com/jmads1401/appointment-bot-demo)** — both, wired into a bot you can run

## A note on numbers

Where these notes quote figures, they come from the private repository's history
and production logs. They are what they are: a solo product with real paying
users, not a system at scale. The engineering problems were real; the traffic
was not large. I would rather say that plainly than imply otherwise.

---

**Jose Manuel Avila** · [github.com/jmads1401](https://github.com/jmads1401) ·
[jose.dossantos@dateoapp.com](mailto:jose.dossantos@dateoapp.com) ·
[joseavila14@outlook.es](mailto:joseavila14@outlook.es)
