# email — the plan

## The verdict, in one paragraph

A mail client I fully control, for my own Gmail, is **feasible with no real
blocker**. The scary part — Google's OAuth verification / CASA wall — is a *growth*
gate (it bites past 100 users or when you want the warning screen gone for the
public), not a single-user gate; Google documents an explicit personal-use
exception. The one genuine trap is the 7-day refresh-token expiry, and that's
defused by a single setting: publish the OAuth app to *Production* (still
unverified). So I keep Gmail's pile and full server-side search, and rebuild the
*surface* — my shortcuts, my triage views — on top of it, with the whole thing
drivable by Claude Code.

> **Interpreting "Gmail's pile."** I'm reading it as the inbox-as-a-pile,
> triage-to-zero model plus labels-as-piles — the thing I like about Gmail — not a
> specific named feature. If you meant something narrower, easy to adjust.

## Architecture: one core, many faces

The same spine as the [slack](../../slack) tool, deliberately shared (one stack to
maintain — see [03-mac-app-and-claude.md](03-mac-app-and-claude.md)):

```
        ┌──────────── email core (access + pile/triage logic) ───────────┐
        │  Gmail API · search/threads/labels · snooze · send · sync loop  │
        └───────────────────────────┬─────────────────────────────────────┘
                                     │
        ┌──────────────┬─────────────┼──────────────┬──────────────────┐
   CLI + Skill      daemon          Mac UI        MCP (later)      cron digest
   (Claude)     (owns secrets,   (my shortcuts,  (typed tools)   (morning pile
                serves the UI)    my layout)                      summary)
```

The core holds all logic; CLI/daemon/UI/MCP are thin adapters. A token refreshed by
one is seen by all.

## The three pieces

- **[01-gmail-access.md](01-gmail-access.md)** — the access layer and the two auth traps
- **[02-pile-ui.md](02-pile-ui.md)** — the pile model + the control Gmail won't give me
- **[03-mac-app-and-claude.md](03-mac-app-and-claude.md)** — the shared Mac-app + Claude-Code stack

## Core interfaces

```
pile(q)          -> messages.list(q='in:inbox is:unread newer_than:2d' | 'label:Pile/ToReply')
archive(id)      -> modify(removeLabelIds=['INBOX'])
label(id, L)     -> modify(addLabelIds=[L])
snooze(id, when) -> remove INBOX + add 'Snoozed/<when>' label  (no native API — I build it)
send(rfc822)     -> messages.send ; reply sets In-Reply-To + threadId
sync loop        -> users.watch + Pub/Sub -> history.list(startHistoryId)  (re-arm daily)
```

## Derisking at a glance

| Dependency | Risk | What saves it |
|---|---|---|
| Verification / CASA wall | Medium | Personal-use exception; n=1 ≪ 100-user cap; click past the unverified screen |
| 7-day refresh token | Medium → solved | Publish app to *Production* (no verification needed to do so) |
| Always-future-proof auth | — | Fallback: 1-seat Workspace + *Internal* app = no wall, no expiry, ever |
| Near-realtime sync | Low | `watch`+Pub/Sub; re-arm daily; else poll `history.list` |
| Snooze / send-later | Low | Not native — build with labels + a scheduler |
| Shared secrets (UI + Claude) | Medium | A daemon owns the one token and refreshes it for everyone |

## What I'd build first (MVP)

1. Own Cloud project, Gmail API, `gmail.modify`, app **published to Production**
   (unverified). Day one: confirm the token is long-lived, not 7-day.
2. A CLI core: `pile`, `archive`, `label`, `search`, `send`, `snooze`.
3. A `SKILL.md` so Claude can triage and draft against it.
4. Then the custom surface — a fast triage view with my own shortcuts.

## Open decisions (my guesses — easy to change)

- **@gmail.com vs Workspace.** I planned for personal Gmail (Production-unverified).
  If you already have a Workspace seat, the *Internal* app path is strictly better
  and removes every grey area — tell me which mailbox.
- **Stay on Gmail.** JMAP/Fastmail is a genuinely cleaner API, but it means leaving
  Gmail, which contradicts "start from Gmail's pile." I kept Gmail.
- **Local-first.** I'd keep automations running locally rather than on a server —
  it keeps Google's CASA risk lower.
