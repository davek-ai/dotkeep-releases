# DotKeep

A native macOS menu bar app for viewing and editing your project's `.env` and `.gitignore` files—without opening a code editor or dropping into vim.

Built by [Machines Readable](https://machinesreadable.com/) for the way you ship now: you barely open source code anymore, yet you still need fast, safe access to environment variables and `.gitignore` rules.

**[dotkeep.app](https://dotkeep.app/)** · **[Latest Release](../../releases)** · **[Machines Readable](https://machinesreadable.com/)**

![Dotkeep main panel](screenshots/dotkeep-main.png)

---

## Install

**Requirements:** macOS 15.7 or later.

### Homebrew (recommended)

```bash
brew install davek-ai/tap/dotkeep
```

**Update:**

```bash
brew upgrade --cask dotkeep
```

**Uninstall:**

```bash
brew uninstall --cask dotkeep
```

### Direct download

1. Download the latest release (`.dmg` or `.zip`) from the **[latest release](https://github.com/davek-ai/dotkeep-releases/releases/latest)** page.
2. Drag **Dotkeep.app** into your **Applications** folder.
3. Open **Dotkeep**. It launches into your menu bar as a ghost icon and opens its panel automatically.
4. When macOS prompts for folder access, allow access to your projects folder (defaults to `~/Documents/src`; you can change it anytime).

> **Beta / Gatekeeper note:** If macOS blocks the first launch because it’s a beta build, **Right-click → Open** on `Dotkeep.app`, or go to **System Settings → Privacy & Security → Open Anyway**.

---

## Quick Start

- **Open / close Dotkeep:** Click the **ghost icon** in the menu bar, press **`⌥⌘E`**, or open Dotkeep from Spotlight / Dock. Click anywhere outside to dismiss.
- **Quick menu:** **Right-click** (or Control-click) the menu bar ghost icon for quick actions:
  - **Settings…** (`⌘,`)
  - **Key Links…**
  - **Choose Path…**
  - **Show in Dock** (optional toggle—off by default)
  - **Quit Dotkeep** (`⌘Q`)
- **Crowded menu bar / MacBook notch:** If macOS hides the ghost icon behind the notch or other icons, Dotkeep detects it, falls back to a floating panel when you press `⌥⌘E`, and offers one-click **Show in Dock**. Once you **`⌘`-drag** the ghost icon closer to the clock, macOS remembers its spot across restarts.

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌥⌘E` | Toggle Dotkeep panel (customizable in Settings) |
| `⌘S` | Save inline edits or deletes |
| `⌘⇧H` | Hide all revealed values immediately |
| `⌘,` | Open Settings |
| `⌘Q` | Quit Dotkeep |

---

## What It Does

### Automatically finds your active project
Dotkeep watches your chosen root folder (default `~/Documents/src`) and ranks projects by the newest activity across **Claude Code**, **Cursor**, **VS Code**, and recent file changes. Pin favorite projects into a **PINNED** section at the top of the sidebar via the toolbar pin icon or right-click menu.

### Safe `.env` & `.gitignore` editing
- **Instant add:** Typing a new variable and clicking **Add** (or pressing Return) saves right away.
- **Guarded edits & deletes:** Inline edits and deletes stay staged until you click **Save** (`⌘S`), with one-click **Revert**.
- **Format-preserving:** Comments, ordering, quoting, `export` prefixes, line endings, and file permissions are preserved untouched.
- **Git protection:** Flags missing `.gitignore` files, unignored `.env` files, staged secrets, and committed env files—with one-click fixes right from the banner, plus an inline `.gitignore` editor tab.

![Dotkeep Git protection warning banner](screenshots/dotkeep-git-guard.png)

### Production warnings & side-by-side Compare
- Files like `.env.production` or `.env.prod` get a red tab and warning banner.
- **Compare** diffs any two env files side-by-side and lets you pull missing or updated keys across with one click. Copying into templates (`.env.example`, `.env.sample`, `.env.template`) copies key names only—never secret values.

![Dotkeep side-by-side Compare view](screenshots/dotkeep-compare.png)

### One-click Provider Key Links
Every variable row has a link icon next to the eye, copy, and delete buttons:
- Auto-matches **63 built-in provider dashboards** (Anthropic/Claude, OpenAI, Google AI Studio, Stripe, Supabase, GitHub, Vercel, Cloudflare, Resend, PostHog, Sentry, Neon, Upstash, Clerk, AWS, and more)—click to jump straight to that provider's API keys page.
- Unknown keys start unset; click the dimmed link icon to save your own URL inline, or manage and override any built-in/custom URL under **Settings → Key links**.

![Dotkeep Settings Key links manager](screenshots/dotkeep-key-links.png)

### Live project pulse & privacy by design
- **At-a-glance strip:** Current git branch and uncommitted count, database/cache hostnames (never credentials, remote hosts highlighted), and local ports (running, taken, or idle).
- **Masked by default:** Secrets auto-hide after 30 seconds of inactivity, with `⌘⇧H`, or when the panel closes. Copied values clear from the clipboard after 30 seconds and are flagged so clipboard managers skip them.
- **Local & zero-dependency:** Your `.env` files stay right in your repo. No vaults, no cloud sync, no third-party packages, no telemetry.

---

## Feedback & Beta

Have feedback, a bug report, or want a provider added? Open an issue in this repository or reach out to [@mreadable](https://x.com/mreadable) or [@davek_btc](https://x.com/davek_btc).
