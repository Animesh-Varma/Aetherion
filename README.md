<img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/logo.svg" width="72" height="72" alt="Aetherion logo">

# Aetherion

**An independent, local-first Android client for Instagram Notes and profiles, built to grow through plugins.**

[Download](https://github.com/Animesh-Varma/Aetherion-app/releases/latest) · [App](https://github.com/Animesh-Varma/Aetherion-app) · [SDK](https://github.com/Animesh-Varma/Aetherion-SDK) · [Hub](https://github.com/Animesh-Varma/Aetherion-hub)

Contact: <animesh_varma@protonmail.com>

> **Status:** public **v0.0.1 (Hedgehog)** preview. It's an early build I'm working on in the open, so expect rough edges. Use accounts and devices you control, and follow the platform's terms.
>
> **Accounts with 2FA are not supported yet.**
>
> Aetherion is an independent project, not affiliated with, authorized by, or endorsed by Meta Platforms, Inc. or Instagram. Instagram is a trademark of its owner. This is an unofficial client for personal use, provided as-is and at your own risk.

## What this is

Aetherion is a small Android app I'm building in the open. It talks to Instagram straight from your phone and keeps your session on the device. There's no Aetherion account, no cloud backend and nothing sitting between you and the app.

Notes and profiles are where it starts, but the plan is bigger than that. The app is built around a plugin runtime and SDK so more of what you can do on Instagram can be added over time without making the core harder to trust or use. The [SDK availability page](https://animesh-varma.github.io/Aetherion-SDK/) tracks what is live-verified today and what is planned next.

## What you can do today

- **Your profile** — see your signed-in account summary and connection state in the Profile tab.
- **Notes, through plugins** — compose a Note with text, styles or colours, music, a location, a GIF, an audience and comments using Set Note. Euterpe can also update your Note from what you're listening to.
- **Plugins from the Hub** — browse the [Aetherion Hub](https://animesh-varma.github.io/Aetherion-hub/), read what a plugin does and what permissions it asks for, then install it with explicit consent.
- **Bring your own plugin** — add a local `.py` plugin from the app. It's marked **Unofficial** and won't update through the Hub.
- **Logs and note history** — the Logs tab shows plugin activity and host steps, and keeps a private on-device history of recent Note changes you can copy with **Copy notes** (last 100 writes; cleared with app data).
- **Preview demo UI** — just want a look around first? Open the app and choose this to browse the screens with demo data, offline.

The app doesn't ship with any plugins built in. Three are listed on the Hub right now:

- **Profile Viewer** — look up a username and open the profile inside Aetherion, including private accounts you already see as a mutual follower.
- **Set Note** — compose a Note with text, music, location, a GIF, styles, audience and comments.
- **Euterpe** — share what you're listening to as your Note, with optional matched music and an idle Note for when nothing is playing.

At v0.0.1, Notes are the only thing Aetherion writes — it doesn't send DMs, follow people, or post stories.

## Try it

1. Download the latest signed APK from [Aetherion-app releases](https://github.com/Animesh-Varma/Aetherion-app/releases/latest).
2. Install it on an Android 10+ device.
3. Sign in with a test account, or choose **Preview demo UI** to browse offline first.
4. Open **Plugins → Hub**, read a plugin's permissions and install it with consent.

## Screenshots

| Profile (demo data) | Plugin Hub | Euterpe details | Install consent |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/profile.png" width="220" alt="Profile screen with demo data"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/hub.png" width="220" alt="Plugin Hub list"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/euterpe.png" width="220" alt="Euterpe plugin details"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/consent.png" width="220" alt="Plugin install consent permissions"> |

## Repositories

This repo is the front door. The actual code lives in three places:

| Repository | What it contains |
|---|---|
| [Aetherion-app](https://github.com/Animesh-Varma/Aetherion-app) | The Android app: profile screen, Notes write path, plugin runtime, logs and note history. |
| [Aetherion-SDK](https://github.com/Animesh-Varma/Aetherion-SDK) | The Python SDK, plugin contract, UI schema, local plugin tools and daily availability reports. |
| [Aetherion-hub](https://github.com/Animesh-Varma/Aetherion-hub) | Plugin manifests, bundles, READMEs, logos and the static [Hub storefront](https://animesh-varma.github.io/Aetherion-hub/). |

## Plugins and the SDK

Aetherion plugins are Python bundles that run inside the app's embedded Python runtime. Each plugin declares the host actions, network hosts and storage it needs; install and update consent shows those permissions and the bundle hash.

If you want to build one, start with the [Aetherion-SDK README](https://github.com/Animesh-Varma/Aetherion-SDK#readme) and try the example check:

```bash
PYTHONPATH=src python -m aetherion.plugin_tools check examples/plugins
```

To list a plugin on the Hub, use the [Submit a plugin](https://forms.gle/kAtqbz25WWVU88Vt9) form. To report a listed plugin, use [Report a plugin](https://forms.gle/ciwifu6R62FmUgBB7).

## Daily availability check

The six currently live-verified SDK items are re-checked daily. The workflow dispatches the check to a private Realme 7 checker and publishes sanitized results on the [SDK availability page](https://animesh-varma.github.io/Aetherion-SDK/) and in the [reports](https://github.com/Animesh-Varma/Aetherion-SDK/tree/master/reports). A failed check, failed sign-in or unreachable device never marks items broken or replaces the last good report; it sends a failure alert instead.

## Privacy and limits

- Your session, device keys and settings stay on your phone. There is no Aetherion server collecting them.
- Plugin secrets are encrypted with Android Keystore, removed when you disable or uninstall the plugin, and the Logs tab hides sensitive values.
- **Only install plugins you trust.** Plugins run in a restricted in-process Python sandbox (AST validation and runtime allowlists), not as separate OS processes. **Reviewed** on the Hub means the plugin is looked over and listed by the maintainer — it is not a security audit.
- Background auto-sync is experimental and subject to Android battery and background limits.
- Euterpe's on-by-default Last.fm fallback reads a volunteer community feed (`lfm.xiffy.nl`), not an official Last.fm API, so it can lag or go offline. Local now-playing requires audible music and switches to the idle Note two minutes after playback stops.
- The platform's terms and underlying protocol can change. This is an early preview, so keep a backup of anything important and use an account you can afford to test with.

## Contact and feedback

- **Email:** <animesh_varma@protonmail.com>
- **Bugs / feature requests:** open an issue on [Aetherion-app](https://github.com/Animesh-Varma/Aetherion-app/issues) or [Aetherion-SDK](https://github.com/Animesh-Varma/Aetherion-SDK/issues)
- **Plugin reports:** [Report a plugin](https://forms.gle/ciwifu6R62FmUgBB7)
- **Plugin submissions:** [Submit a plugin](https://forms.gle/kAtqbz25WWVU88Vt9)

## License

Copyright (C) 2026 Animesh Varma. Aetherion is licensed under **GPL-3.0-or-later** — see the `LICENSE` file in each repository. Aetherion-app also includes third-party components; see its `THIRD-PARTY-NOTICES.md`.
