# Postmortem: a two-character typo that only fired for other people

**Date:** 2026-06-26
**Severity:** high — the admin panel was unreachable for any user who needed 2FA
**Detection → resolution:** ~10 minutes once it was taken seriously
**Time latent:** weeks

*Published with customer names removed. Everything else is as written at the time.*

---

## Symptom

Cloudflare returned a 5xx on the 2FA verification POST, for users whose device
was not marked as trusted.

## Root cause

Inside an `express-session` `regenerate` callback:

```js
const clienteId = pending.clienteId;   // ← declared with an "e"
...
recordAction({
    clientId, actor: `${role}:${userId}`,   // ← shorthand for clientId, no "e"
    action: 'login_ok',
});
```

The variable in scope was `clienteId`. The shorthand `{ clientId }` referenced a
variable that did not exist → `ReferenceError`.

The throw happened *inside the session store's callback*, which left the session
in an inconsistent state and the response unterminated. Cloudflare saw a hung
upstream and reported 5xx. Nothing in the app's own error log looked like a
login failure, which is why the first report went nowhere.

Two lines. The same mistake, copy-pasted once.

## Why it stayed hidden

The bug lived on exactly one branch of the login flow:

| Path | Result |
|---|---|
| Trusted device → `finalizeLogin` | correct variable · **no bug** |
| 2FA grace period active | same correct path · **no bug** |
| Untrusted device + 2FA enabled | the callback with the typo · **crash** |

I log in from my own laptop, which is a trusted device. I had never taken that
branch. It only surfaced when I signed in as a customer on a fresh session.

This is the part worth generalising: **the code path you personally never take
is the one that ships broken.** Trusted-device logic, first-run flows, the
password reset, the second seat on an account — anything where the developer's
own usage is structurally different from a new user's.

## What made it worse

A customer reported it in the morning. I dismissed it as coincidence with that
day's deploy.

The deploy had not introduced anything. The typo had been latent since the
function was written; the customer was simply the first person to log in from an
untrusted device. Dismissing a user report because it correlates with a deploy
is a reasonable-sounding move that cost several hours.

**A failed authentication POST always warrants reading the logs.** There is no
version of that report that is not worth ten minutes.

## Fix

```diff
-        recordAction({
-            clientId, actor: `${role}:${userId}`,
+        recordAction({
+            clientId: clienteId, actor: `${role}:${userId}`,
```

Then a grep across the file for every other `session.regenerate` callback. The
two remaining instances passed the field explicitly and were correct. No further
occurrences.

## Actions taken

**1. Every change goes through a PR — including urgent hotfixes.**
This fix went straight to `main` under pressure, which broke traceability of the
one commit most likely to be re-examined later. Branch, push, PR, merge costs
about thirty extra seconds. This postmortem was filed as the retroactive PR.

**2. Do not dismiss user reports that coincide with a deploy.**
Correlation with a release is weak evidence. The typo predated it by weeks.

**3. Lint for undefined references.**
An `eslint` rule for undeclared variables catches this class at lint time
without executing anything. That it was caught by a customer instead of a linter
is the actual failure here — the bug is trivial, the absence of the check is not.

## The uncomfortable part

Every element of this was mundane: a typo, a variable naming inconsistency
(`cliente` vs `client` in one codebase), a shorthand that silently referenced
the wrong name, an error swallowed by a library callback, and a developer whose
own usage pattern could never trigger it.

None of it is exotic. All of it is preventable by tooling that was not switched
on. Postmortems are more useful when they end at "the check we did not have"
than at "I should be more careful", because only one of those is actionable.

---

**See also:** [engineering notes index](../README.md)
