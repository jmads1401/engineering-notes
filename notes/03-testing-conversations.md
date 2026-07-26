# Testing conversations, not messages

*The bugs that only exist in sequence, and why extracting a pure function to
test them hides them.*

---

## The bug

```
patient: hola
bot:     ¿Qué hora te sirve?
patient: 11:00
bot:     ¿Qué hora te sirve?
patient: TE DIJE 11:00
bot:     ¿Qué hora te sirve?
```

Every one of those replies is individually correct. A unit test on the reply
handler passes. A prompt eval — one message in, one message out — passes,
because the reply *is* a reasonable answer to that message.

The bug only exists in sequence. To see it, something has to hold the
conversation.

Three of these reached real customers before I built the harness. Each one had
been "fixed" by a prompt tweak that could not be verified, which is another way
of saying it had not been fixed.

## Why not extract a pure function

The instinct is to pull a clean `handleMessage(text) -> reply` out of the
controller and test that. It is the wrong move, because the refactor deletes the
bugs you are hunting.

What gets left behind: the debounce window, the self-service menu state, the
intermediate classifiers, the operator handoff, the writes to the database.
That is where production failures live. A pure function tests the one part that
was already easy to reason about.

So the harness does the opposite. It leaves the controller alone and swaps what
is underneath:

```
   ┌─────────────────────────────────────────────┐
   │  THE REAL BOT — untouched, unaware          │
   │  debounce · menu state · classifiers ·      │
   │  operator handoff · database writes         │
   └───────────────┬─────────────────────────────┘
                   │  transport.on / transport.send
   ┌───────────────┴─────────────────────────────┐
   │  fake transport         temp database       │
   │  captures outbound      thrown away after   │
   │  splits user/operator   every scenario      │
   └─────────────────────────────────────────────┘
```

The bot registers a handler and calls `send`, exactly as in production. It
cannot tell the difference. Two hooks behind one env var were enough to make it
practical: skip the "human typing" delay, and drop the debounce from 15s to
50ms.

## The workflow

1. Copy the real conversation out of the database.
2. Seed the state it started from.
3. Put the patient's messages in as turns.
4. Write the assertion that **captures the bug** — `not_contains: ['the broken sentence']`, or `different_from_previous_turn: true`.
5. Run it. **It must fail.**
6. Fix the bug. Run again. It passes.
7. Commit the scenario.

Step 5 is the one people skip, and skipping it is how a suite fills up with
assertions that were never capable of failing. I have written an assertion,
watched it pass immediately, and only then noticed it was checking something the
bot never says either way.

## Two assertions that earned their keep

**`different_from_previous_turn`** — the anti-loop check. It is the only
assertion in the suite that can see the bug at the top of this note, and it
catches an entire family of failures with one line.

**Family matching on control tags.** A tag the model was told to emit as
`[BOOKING_DATA]` came back as `[BOOKING_DATOS]`. Exact matching saw no tag, so
an assertion checking "did not leak `[BOOKING_DATA]`" passed while the mutated
tag was going out to a customer. The assertion that catches it has to be fuzzy,
because the model mutating the spelling *is* the bug.

## What it costs

The scenarios call the real model, which is the point and also the bill: a few
cents and a few minutes for a suite of a dozen. That makes it a pre-merge gate
on prompt and flow changes, not a per-commit hook. Anything cheap enough to run
on every commit is not exercising the part that breaks.

## Where it ended up

Extracted and open-sourced as
**[chat-scenario-harness](https://github.com/jmads1401/chat-scenario-harness)** —
zero dependencies, 29 tests, including one that asserts the harness correctly
*fails* a deliberately looping bot. A harness that cannot fail is worse than no
harness.

---

**See also:** [Code decides, the model phrases](01-code-decides-model-phrases.md)
— several loop bugs stopped being possible once the decision left the prose.
