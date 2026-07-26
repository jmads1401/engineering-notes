# Code decides, the model phrases

*The single change that removed the most classes of bug.*

---

## The design I started with

The assistant was told to emit a control tag when it wanted something to happen:

```
Great, I've booked you for Friday at 11:00. [BOOKING_CREATED: 2026-07-31 11:00]
```

The backend read the tag, wrote the booking, stripped the tag, and sent the rest.

It is an appealing design. The model already understands the conversation, so
letting it declare the outcome feels like it saves a layer. It works in a demo.
It works for weeks.

## Everything that goes wrong

**The tag mutates.** `[BOOKING_DATA]` comes back as `[BOOKING_DATOS]` one turn in
a few hundred. The parser does not recognise it, so nothing is booked *and*
nothing is stripped — the raw tag ships to the customer. One bug, two failures,
and the visible one is the embarrassing one.

**The sentence is false when it is written.** At the moment the model writes
*"I've booked you for Friday"*, nothing has been booked. The claim is composed
first and made true afterwards, if the parse succeeds. When it does not, the
customer has been told something that never happened, and they show up.

**The tag arrives without the sentence.** Or the sentence without the tag. Now
you need a policy for a half-stated outcome, and every policy is wrong for some
conversation.

**You are parsing intent back out of prose.** The intent was structured before
the model turned it into English. Reading it back out is a lossy round trip you
chose to take.

**Prompt edits become production incidents.** The tag format lives in the
prompt. Rewording an unrelated paragraph changes the tag's reliability, and you
find out from a customer.

## The inversion

Decide first. Write to the database. Then tell the model what happened and ask
it to say it nicely.

```
                 BEFORE                               AFTER

           message arrives                      message arrives
                  │                                    │
                  ▼                                    ▼
            model replies                     ┌─ decide() ──────────┐
                  │                           │ check availability  │
                  ▼                           │ write the booking   │
        parse tags out of text                └──────────┬──────────┘
                  │                                      │
                  ▼                                      ▼
        write the booking (maybe)          model phrases the OUTCOME
                  │                                      │
                  ▼                                      ▼
                 send                                  guard → send
```

The model's job shrinks to the one thing it is genuinely better at than code:
turning a fact into a sentence a person wants to read.

Concretely, the prompt gains a block:

```
[OUTCOME] The appointment IS NOW BOOKED for 11:00. Confirm it warmly. [END]
```

and *"your appointment is confirmed"* becomes a true sentence at the moment it
is composed. Which matters for more than tidiness: it is what lets the output
guard check it. A guard cannot validate "will be true shortly".

## What this does not fix

Intent recognition is still hard, and it moved rather than disappeared — you
still have to decide that *"11 works for me"* is an acceptance and *"do you have
11?"* is a question. That is now a classifier or a tool call with a typed
result, which can be tested, versioned and measured. It is a better place for
the problem to live, not an absence of the problem.

The migration also cannot be done in one release. Both paths ran side by side
behind a per-tenant flag for weeks: new tenants defaulted to the new engine,
existing ones were moved one at a time once their conversations looked right.
A big-bang switch on a system people are actively booking through is not a
thing you get to do twice.

## The general shape

> Let the model interpret. Do not let it decide.

Every place an LLM output is *parsed* to trigger a side effect is a place where
a rewording becomes an outage. The parse is a coupling between prose and
behaviour, and prose is the least stable interface you will ever depend on.

---

**See also:** [Guarding LLM output](02-guarding-llm-output.md) ·
[appointment-bot-demo](https://github.com/jmads1401/appointment-bot-demo) implements this ordering in ~200 lines
