# The pile + the control I'm missing

## What "the pile" gives me, and that it maps cleanly to the API

The thing I want to keep from Gmail is the **pile**: one inbox you triage to zero,
with labels as sub-piles, threads as the unit, and fast search to pull anything
back. All of it is first-class in the Gmail API:

- **The pile** → `messages.list(q=...)` with Gmail's full search syntax
  (`in:inbox is:unread newer_than:2d`, `label:Pile/ToReply`).
- **Sub-piles** → labels; move with `modify(addLabelIds/removeLabelIds)`.
- **Threads** → `threads.list` / `threads.get` (native conversations).
- **Triage** → archive is just `removeLabelIds:['INBOX']`.

So the data model is solved. The point of the project is the **surface**.

## What I'm rebuilding (the "more control" part)

| Want | Gmail gives me | My client does |
|---|---|---|
| My own keyboard shortcuts | Fixed, web-only | Any binding I want, in a native surface |
| Triage views (by pile, by sender, by age) | Limited | Arbitrary saved `q=` queries as views |
| Snooze | The web UI has it; **the API doesn't** | `removeLabelIds:['INBOX'] + 'Snoozed/<wake>'` label + a scheduler that re-adds INBOX at wake time |
| Send-later | **No API** | Store a draft + a scheduler that calls `messages.send` at the target time |
| Layout / density | Fixed | Mine |

The two gaps to be aware of are **snooze** and **scheduled-send** — neither exists
in the API, both are easy to build, and v1 triage (archive/label/read/search)
needs neither.

## Interfaces

```
# the pile, as queries
pile(q)              -> messages.list(userId='me', q=q)
conversations(q)     -> threads.list(q=q)
hydrate(id, fmt)     -> messages.get(id, format='metadata'|'full')

# triage
archive(id)          -> modify(id, removeLabelIds=['INBOX'])
label(id, L)         -> modify(id, addLabelIds=[L])

# built features (no native API)
snooze(id, wake_ts)  -> modify(id, removeLabelIds=['INBOX'],
                                    addLabelIds=[ensure_label(f'Snoozed/{wake_ts}')])
   scheduler@wake_ts -> modify(id, removeLabelIds=[snooze_label], addLabelIds=['INBOX'])
send_later(mime, ts) -> drafts.create(...) ; scheduler@ts -> drafts.send()

# compose
send(rfc822)         -> messages.send(body={'raw': b64url(mime)})
reply(tid, rfc822)   -> set In-Reply-To/References + body={'raw':..., 'threadId':tid}
```

## Where Claude Code fits

The same core (CLI + Skill) lets Claude work the pile: "summarize what's in
`Pile/ToReply`," "draft a reply to the thread from X," "snooze everything from
newsletters till Saturday," "give me a morning digest of the pile." The scheduler
that powers snooze/send-later is also what a cron digest hooks into. Stack details:
[03-mac-app-and-claude.md](03-mac-app-and-claude.md).
