# Ship it in shadow mode

*How to deploy a guardrail without finding out in production that it rewrites
correct answers.*

---

## The temptation

You have built a guard. It catches the hallucinated slot in every test you have
written. The obvious next step is to turn it on.

Do not turn it on.

A guard has two failure modes, and you have only measured one of them. You know
it catches bad answers. You have no idea how often it flags good ones — and a
false positive is not a neutral event. It takes a correct, natural reply, throws
it away, and sends the customer a rewrite that is stiffer, or a generic fallback
that answers nothing. The customer experiences that as the assistant getting
worse, which is exactly what you deployed the guard to prevent.

## Three modes

```
off      does nothing. Escape hatch during an incident.

shadow   audits every response, records the verdict,
         ships the original anyway.          ← deploy this one

enforce  a dirty verdict blocks: regenerate once,
         re-audit, else safe fallback.
```

Shadow mode costs exactly the same two API calls as enforce. It produces exactly
the same verdicts. The only difference is that it never touches user-facing
text.

So you run it for a week and read the log. Every `shadow_dirty` event is a
response the guard *would* have blocked. Go and read them. Two things happen:

- Some are real catches you had not seen. Good — you now know the rate.
- Some are correct answers your guard misunderstood. Those are the ones you
  could not have found any other way, and each one is a customer you would have
  annoyed.

Only when the second pile stops growing do you flip to enforce, per tenant,
watching the same log.

## How it ended

It is in `enforce` now. The shadow period did what it was supposed to do: the
false-positive pile stopped growing before the flip, so nothing broke on the day
it started blocking.

The numbers since are worth reporting plainly, because they are the case for
regenerating rather than falling back on the first dirty verdict: of 30 blocked
responses, 20 came back clean after one regeneration. Two thirds of the blocks
cost the patient nothing but a little latency. Ten fell through to the fallback
message — the honest cost of the guard, and small enough to keep paying.

Had I skipped shadow, I would have learned the same numbers from customers.

## The detail that matters more than it looks

An unrecognised mode string degrades to `shadow`, never to `enforce`:

```js
const mode = String(value || 'shadow').trim().toLowerCase();
return VALID_MODES.has(mode) ? mode : 'shadow';
```

A typo in an environment variable — `enfroce` — must not start rewriting what
customers read. Defaults should fail toward the mode that changes nothing.

The same logic runs the other way for a missing judge: no model configured
returns *dirty*, not clean. In shadow that surfaces the misconfiguration in
telemetry; it does not quietly disable the guard and let you believe it is
running.

## Measure both directions

A guard measured only on what it blocks drifts toward blocking everything —
every additional check looks free when you are not counting what it costs. So
the test suite has scenarios asserting that a **correct** answer passes through
**untouched**, and the telemetry counts `original` alongside `blocked`.

If `blocked` climbs and nobody is watching `original`, you have not built a
guardrail. You have built a way to replace your product with a fallback message.

## The general shape

> Any control that can override user-facing behaviour should be observable
> before it is enabled.

It generalises past LLM guards — a new spam filter, a fraud rule, a rate limiter.
Log the decision, do not act on it, read the log, then act. The instinct to skip
this comes from confidence in the rule. The rule is not the risky part; the
inputs you have not seen yet are.

---

**See also:** [Guarding LLM output](02-guarding-llm-output.md) ·
[llm-output-guard](https://github.com/jmads1401/llm-output-guard) implements all
three modes.
