# Mac-app framework for a custom-UI client

> **Hand-authored note.** The automated researcher for this area died on infra
> (connection dropped on the final response) on two attempts, so unlike the other
> research notes this one is engineering judgment rather than a fresh web sweep. The
> conclusions are stable and low-controversy; verify framework version specifics
> before building. Shared by the email and slack tools.

## The question

Which framework should a custom-UI macOS client use, given: I want maximum control
over the UI and rich keyboard shortcuts, the heavy logic already lives in a Python
daemon (so the UI is a *thin* client over localhost HTTP), and Claude Code should be
able to help build and drive it?

## Options

### Local web app / PWA (no native shell)
- **What:** the UI is a web app talking HTTP/JSON to the daemon; opened in a browser
  or installed as a PWA.
- **Pros:** fastest iteration; Claude Code can build and test it directly; zero
  native toolchain; trivially cross-machine.
- **Cons:** no global hotkeys; weak menu-bar/tray presence; iOS-style push
  limitations; not a "real app" feel.
- **Fit:** **best starting point** — proves the UI and the daemon API cheaply.

### Tauri v2 (Rust shell + web frontend)
- **What:** a small native shell (Rust) hosting a web frontend (the same web app),
  with native APIs for tray, global shortcuts, notifications, deep links.
- **Pros:** keeps the web frontend (so UI iteration stays fast) but adds real system
  integration; small bundle (~5–10 MB) and low RAM vs Electron; the shell can be kept
  thin since logic stays in the Python daemon.
- **Cons:** Rust shell is another language to touch; macOS uses the system WebView
  (fine for a Mac-only personal tool, but not Chromium).
- **Fit:** **promote here** when I want global shortcuts + menu-bar + native feel.

### Electron
- **Pros:** most mature, biggest ecosystem, bundles a known Chromium.
- **Cons:** heavy (~100 MB+, more RAM); it's literally what the Slack app I'm trying
  to escape is built on.
- **Fit:** only if I depend on a Chromium-only capability.

### Native SwiftUI / AppKit
- **Pros:** tightest macOS integration, best performance, no webview, single signed
  binary.
- **Cons:** most code; slowest iteration; the UI logic is Swift, which fragments the
  otherwise-Python stack and means Claude integration is rebuilt separately.
- **Fit:** only if deep integration (system-wide overlays, etc.) becomes essential.

## Recommendation

**Local web app first → Tauri v2 when it needs to feel native.** This keeps UI
iteration fast and Claude-buildable, gives a small/maintainable footprint, and lets
the same web frontend carry from prototype to shipped app. Keep the Tauri shell
thin; logic stays in the Python core/daemon. Reserve native SwiftUI for the case
where macOS integration, not UI freedom, is the binding constraint.

## "Will I actually maintain this?" — the real risk

The maintenance trap is choosing a stack whose *shell* is heavy enough that small UI
changes feel like chores. Mitigations: keep all logic in the Python core (the shell
renders and forwards, nothing more); start as a web app so there's a working UI
before any native commitment; only adopt Tauri once the web UI is something I use
daily. If the native shell ever feels like a burden, the web app still runs on its
own — the fallback is built in.
