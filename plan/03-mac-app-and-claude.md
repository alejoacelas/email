# The shared stack: Mac app + Claude Code

> This stack is **shared by the email and slack tools on purpose** — one thing to
> learn, one thing to maintain. The slack tool points here
> ([../../slack/plan/03-shared-stack.md](../../slack/plan/03-shared-stack.md)).
>
> The Claude-exposure and secret-sharing sections are web-researched
> ([research/platform-claude-exposure.md](research/platform-claude-exposure.md)).
> The Mac-app framework pick is my engineering judgment
> ([research/platform-mac-framework.md](research/platform-mac-framework.md)) — the
> automated researcher kept dying on infra before returning; the conclusions are
> stable and low-controversy, but treat the framework call as "sensible default,"
> not "verified."

## The principle: one core, thin adapters

Both tools are the same shape. Put **all logic in one importable core** (a Python
package — the language the vendored Slack client already uses). Everything else is a
thin adapter:

```
            ┌──────────── core library (per provider) ────────────┐
            │  GmailClient / SlackClient  ·  no secret I/O here    │
            └───────────────────────────┬──────────────────────────┘
                                         │
   ┌─────────────────┬───────────────────┼──────────────────┬─────────────────┐
 CLI + Skill       daemon              Mac UI            MCP (later)       cron / hooks
 (Claude, primary) (owns secrets,      (HTTP/JSON        (typed tools,     (digests →
                    serves the UI)      to the daemon)    deferred)         markdown)
```

The UI and Claude don't talk to *each other* — they both talk to the same core. A
token refreshed in one place is seen everywhere.

## Exposing to Claude Code: CLI + Skill first, MCP later

The research validated the instinct to share a backend but corrected the surface:

- **Primary = CLI + a `SKILL.md`** (exactly the reference's approach). The real value
  of these integrations is *procedural knowledge* — resolve Slack user IDs before
  quoting, disambiguate Slack-Connect users, pick the right workspace, the digest
  format. That lives naturally in a Skill, **not in typed tool schemas**. CLI+Skill
  also has the fewest moving parts: nothing must be running, and it works identically
  interactive, headless (`claude -p`), and on cron.
- **MCP = an optional thin wrapper, added later.** Its old "floods the context" cost
  is now neutralized (Claude Code defers MCP tools behind tool-search), but it still
  adds a process, config, and an approval flow — and you'd ship a Skill *anyway* for
  the procedural rules. Add MCP only when a second MCP client appears.
- **Plain CLI with no Skill** loses the hard-won rules (wrong attribution, wrong
  workspace). Don't.
- **cron/hooks** are a *delivery* mechanism, not a tool surface — perfect for the
  "morning digest → markdown" use case, on top of one of the above.

## The real dependency: one secret store for UI *and* headless Claude

Both consumers need the *same live tokens*. Gmail access tokens expire ~hourly;
Slack browser tokens rotate with the session. If each consumer keeps its own copy,
whoever refreshes leaves the other stale — and you double the leak surface.

**Solution: a localhost daemon is the single secret-holder.** Run it as a
user-session **LaunchAgent** (so the login Keychain is unlocked — classic `crontab`
can't reach it). It reads **one** Keychain item at startup, holds tokens in memory,
performs all refresh, and writes back atomically. The UI, CLI, and MCP call the
daemon and **never see raw tokens** — they get results. This single move fixes three
problems at once: token drift, the per-binary Keychain ACL prompt, and headless
Keychain access. Keep `ANTHROPIC_API_KEY` for headless Claude as a *separate* env
secret.

MVP shortcut: skip the daemon, let each caller use the core library directly and
read one Keychain item (or a `chmod 600`, gitignored `config.json` as the leakiest
acceptable floor). Add the daemon when the UI needs shared live state or push.

## Mac-app framework

For a custom-UI macOS client where I want maximum control over the UI and rich
keyboard shortcuts, and the heavy logic already lives in the Python daemon:

| Framework | UI freedom | Shortcuts / system | Footprint | Maintenance | Fit |
|---|---|---|---|---|---|
| **Local web app / PWA** | High | Weak (no global hotkeys, weak menu-bar) | Tiny | Lowest | **Start here** — fastest iteration, Claude can build/test it |
| **Tauri v2** (Rust + web) | High | Strong (tray, global hotkeys, native notifs) | Small (~5–10 MB) | Low–med (Rust shell, but kept thin) | **Promote here** for the "real app" feel |
| Electron | High | Strong | Heavy (~100 MB+, more RAM) | Med | Only if I lean on a Chromium-only feature |
| Native SwiftUI/AppKit | High | Best | Small | High (most code; fragments the stack) | Only if deep macOS integration becomes essential |

**Recommendation:** build the UI as a **local web app first** (it just talks HTTP to
the daemon — Claude Code can iterate on it directly), then **wrap it in Tauri v2**
when I want global shortcuts, a menu-bar presence, and an app that feels native.
Keep the Tauri Rust shell thin — logic stays in the Python core, not the shell.
Deviate to **native SwiftUI** only if I need system-wide overlays or the tightest
integration, accepting that it splits the stack.

## Interfaces

```
# core library — the only place provider logic lives (no secret I/O)
class SlackClient(creds): channels() · history() · search() · send() · resolve_user() ...
class GmailClient(creds): threads() · thread() · draft() · send() · modify() ...

# credential store — refresh lives here so all surfaces share one refresh
class SecretStore: load() -> Credentials ; save(c)   # Keychain | Daemon | Plaintext(MVP)

# daemon (UI surface + secret owner) — 127.0.0.1, loopback token, LaunchAgent KeepAlive
GET /slack/history?channel=&limit= · POST /slack/send {...}
GET /gmail/threads?q= · POST /gmail/send {...}
GET /events                         # SSE/WS: live mentions, new mail → UI badges + digest hooks

# Claude surface — CLI subcommands map 1:1 to core methods, JSON to stdout, + SKILL.md
tool slack history|search|send|resolve-user ...
tool gmail threads|draft|send|archive ...
```
