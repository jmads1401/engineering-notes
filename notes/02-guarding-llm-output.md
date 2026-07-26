# Guarding LLM output

*Two judges plus a deterministic validator. Why "ask another LLM if this is OK"
does not work, and what does.*

---

## The failure

```
patient: anything on Friday?
bot:     Great news — I can see you Friday at 10:30.
```

There is no 10:30. The calendar has 09:00 and 11:00. Nothing crashed. The
patient shows up at 10:30 to a closed door, and the doctor finds out from them.

This is not an exotic failure. A model given a list and asked to be helpful will
round to a friendlier number, agree with a time the caller proposed, or invent
one that fits the rhythm of the conversation. Every prompt revision reduced the
rate. None got it to zero, and each one regressed something else.

## What does not work

**Prompt harder.** The obvious move, and the one with the worst ratio of effort
to result. You are negotiating with a system that has no obligation to comply,
and you have no way to know you have finished.

**Ask a second LLM "is this response OK?"** It is guessing too. Give it the
calendar and it *still* has to perform set membership — is `10:30` in
`["09:00", "11:00"]` — which a `for` loop does perfectly, every time, for free.
You have added latency and cost to make a decision worse.

**Regex the output.** Catches `[SYSTEM]` echoed verbatim. Misses *"my
instructions don't let me do that"*, which is the same leak in prose. When I
audited real leaks in production logs, searching only for bracketed labels
undercounted them by roughly three to one — the ones that mattered were
paraphrases, and the verbatim ones were the easy case anyway.

## The split

> **An LLM is good at "what did this sentence promise?"**
> **Code is good at "is 10:30 in this list?"**

So the model never decides whether the response is acceptable. It converts prose
into structured claims, and then plain JavaScript checks those claims against
the real calendar.

```
                    candidate response
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
      judge A: extractor          judge B: leak auditor
      prose → claims              independent — no ground
      "offers 10:30 on 07-31"     truth, no claim taxonomy
              │                           │
              ▼                           │
      ┌───────────────┐                   │
      │ CODE checks   │                   │
      │ vs. calendar  │                   │
      └───────┬───────┘                   │
              └─────────────┬─────────────┘
                            ▼
                    off │ shadow │ enforce
```

## Why two judges, combined unevenly

| What | Decided by | Why |
|---|---|---|
| Claims about state | **Code**, against ground truth | There is a right answer. Do not take a vote on it. |
| Semantic leaks | **Consensus of both judges** | No ground truth exists to check against. |

Single-judge leak detection was the largest source of false positives. A
perfectly ordinary sentence — *"pick whichever time suits you from this table"*
— gets flagged, the reply is rewritten into something stilted, and the customer
notices that the assistant got weird. Requiring both judges to independently
flag the same thing cut that to near nothing.

For this to mean anything, the judges must be genuinely independent. The leak
auditor is given only the user message and the candidate reply — no calendar, no
claim taxonomy, no knowledge of what the other judge is doing. Two judges
sharing context share blind spots, and then consensus is theatre.

## Three details that took a production incident each

**Judge output is a pointer, not evidence.** The extractor will confidently
report `time: "11:00"` for a reply that only said *"later this week"*. Validating
that blocks a correct answer over the judge's own invention. So a claim is
checked only when the text *the customer will actually read* names a concrete
time.

**Quoting a leak back into a prompt reopens the leak.** Telling the model
`INTERNAL_LEAK in "..."` fixes far more drafts on the first try than bare
`INTERNAL_LEAK` — it stops re-reading its own draft blind. But that fragment was
written by a judge that just read attacker-influenced text. It gets stripped of
brackets (an echoed `[END]` would close a system block early and expose the
rest), truncated to eight words (too short to carry a working directive), and
JSON-escaped. A correction prompt is still a prompt.

**A judge outage is not a dirty response.** If every risk is a judge error,
nothing was shown to be wrong — the validators could not run. Regenerating asks
the model to fix problems nobody identified. Skip to the fallback and emit a
distinct event, so the dashboard reads as the infrastructure problem it is
instead of a spike in hallucinations.

## Cost

Two judge calls per audited turn, in parallel behind a clamped timeout, on a
small fast model. The judge does not need to be as capable as the model it is
judging; it needs to be consistent and cheap. Added latency is one call, not
two.

## Where it ended up

Extracted, generalised and open-sourced as
**[llm-output-guard](https://github.com/jmads1401/llm-output-guard)** — zero
dependencies, provider-agnostic, 48 tests.

---

**See also:** [Ship it in shadow mode](04-shadow-mode.md) — how to deploy this
without rewriting correct answers on day one.
