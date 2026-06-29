# Gmail access

## Recommendation

Gmail REST API on my **own Cloud project**, OAuth installed-app flow, app
**published to Production (unverified)**, single scope **`gmail.modify`**, realtime
via `users.watch` → Pub/Sub → `history.list`. Pre-validate the fallback (1-seat
Workspace + *Internal* app) so I can switch with the same code if Google ever
tightens.

`gmail.modify` is one restricted scope that covers read + send + label + archive +
trash — everything except permanent delete.

## The two traps, and why neither blocks me

**1. The verification / CASA wall is a growth gate, not a personal gate.**
Restricted `gmail.*` scopes normally trigger a CASA security assessment
(~$540–$10k+/yr). But Google documents an explicit exception, verbatim: *"if you
are the only user of your app… you might be comfortable advancing through the
unverified app screen."* The wall only actually bites past **100 users** or when
you want the warning screen removed for the public. At n=1 I'm far inside it:
create my own project, don't submit for verification, and click **Advanced → Go to
app** once on first auth.

**2. The 7-day refresh-token death is tied to "Testing" status — flip to
Production.** Google issues 7-day refresh tokens *only* while the OAuth app's
publishing status is **Testing**. Clicking **Publish app** → *In production*
(which does **not** require verification) removes that clock, leaving only the
benign 6-month-inactivity rule — irrelevant for a daily driver.

> **Day-one check before building on this:** authorize once and inspect the granted
> refresh token's actual lifetime. If Production-unverified still hands back a 7-day
> token, switch to the Workspace+Internal fallback immediately.

## Fallbacks, in order

1. **1-seat Google Workspace + OAuth *Internal* app** (~$7–14/mo). No verification
   ever, no CASA, no warning screen, no token expiry, no user cap. The bulletproof
   "just works forever" path — same code, different account type. Use this if I
   already pay for Workspace, or the moment the personal-Gmail grey area annoys me.
2. **IMAP + SMTP with an app password.** Sidesteps OAuth/verification entirely;
   app passwords don't expire; Gmail's IMAP extensions even expose labels, threads,
   and search. But "less secure apps" is already gone and app passwords are the last
   legacy door — treat as an **emergency backup**, not the foundation.
3. **JMAP via Fastmail.** By far the cleanest API (one bearer token, batched calls,
   native push) — but it means leaving Gmail. Only if I decide to migrate anyway.

## Realtime & quota

- **Push:** `users.watch` binds the mailbox to a Pub/Sub topic; each notification
  carries a `historyId`; `history.list` returns the deltas. **Re-arm `watch` daily**
  (it lapses after 7 days, silently). On a stale-`historyId` 404, do a bounded
  re-sync and re-baseline.
- **No Pub/Sub?** Poll `history.list` every N seconds — at single-user volume it's
  trivially within quota and infra-free.
- **Quota is a non-issue:** the May-2026 model gives 6,000 units/min/user; one
  user's load is a rounding error.

## Two features Gmail's API does *not* have

Snooze and scheduled-send have **no API methods** — I build them myself (labels +
a scheduler). That's fine; they become first-class in *my* client. Details in
[02-pile-ui.md](02-pile-ui.md).

Full options, quota costs, and citations: [research/gmail-access.md](research/gmail-access.md);
adversarial check: [research/redteam-gmail-verification.md](research/redteam-gmail-verification.md).
