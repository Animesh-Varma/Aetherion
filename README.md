# AETHERION

**An independent, local-first Android client for Instagram, built to grow through plugins.**

![Version](https://img.shields.io/badge/Version-v0.0.1%20Preview-blue?style=flat-square)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg?style=flat-square)

Aetherion is a small Android client for Instagram that I'm building in the open. It talks to Instagram straight from your phone and keeps your session on the device — there's no Aetherion account, no cloud backend, and no server sitting between you and the app.

I'm starting small, but this isn't meant to stay a narrow slice of Instagram. The app is built around a plugin runtime and SDK so more of the client can be added over time without making the core harder to trust or use.

> [!NOTE]
> **Status:** public **v0.0.1 (Hedgehog)** preview. Expect rough edges while it's early. Use accounts and devices you control, and follow the platform's terms.
>
> **2FA:** accounts with two-factor authentication are not currently supported.
>
> Aetherion is an independent project, not affiliated with, authorized by, or endorsed by Meta Platforms, Inc. or Instagram. Instagram is a trademark of its owner. This is an unofficial client for personal use, provided as-is and at your own risk.

---

## Try it

1. Download the latest signed APK from [Aetherion-app releases](https://github.com/Animesh-Varma/Aetherion-app/releases/latest).
2. Install it on an Android 10+ device.
3. Sign in with a test account, or choose **Preview demo UI** to browse offline first.
4. Open **Plugins → Hub**, read a plugin's permissions, and install it with consent.

---

## Screenshots

| Profile (demo data) | Plugin Hub | Euterpe details | Install consent |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/profile.png" width="220" alt="Profile screen with demo data"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/hub.png" width="220" alt="Plugin Hub list"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/euterpe.png" width="220" alt="Euterpe plugin details"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/consent.png" width="220" alt="Plugin install consent permissions"> |

---

## Repositories

This repo is the front door. The actual code lives in three places:

| Repository | What it contains |
|---|---|
| [Aetherion-app](https://github.com/Animesh-Varma/Aetherion-app) | The Android client: profile screen, write path, plugin runtime, logs and history. |
| [Aetherion-SDK](https://github.com/Animesh-Varma/Aetherion-SDK) | The Python SDK, plugin contract, UI schema, local plugin tools and daily availability reports. |
| [Aetherion-hub](https://github.com/Animesh-Varma/Aetherion-hub) | Plugin manifests, bundles, READMEs, logos and the static [Hub storefront](https://animesh-varma.github.io/Aetherion-hub/). |

---

## Plugins

The app doesn't ship with any plugins built in. Open **Plugins → Hub** in the app to browse what's listed on the Aetherion Hub, read what a plugin does and what permissions it asks for, then install it with explicit consent. Three plugins are listed right now:

- **Profile Viewer** — look up a username and open the profile inside Aetherion, including private accounts you already see as a mutual follower.
- **Set Note** — compose a Note with text, music, location, a GIF, styles, audience and comments.
- **Euterpe** — share what you're listening to as your Note, with optional matched music and an idle Note for when nothing is playing.

You can also add a local `.py` plugin yourself from the app with **Add plugin**. Local plugins are marked **Unofficial** and won't update through the Hub.

To build a plugin, start with the [Aetherion-SDK README](https://github.com/Animesh-Varma/Aetherion-SDK#readme) and try the example check:

```bash
PYTHONPATH=src python -m aetherion.plugin_tools check examples/plugins
```

To list a plugin on the Hub, use the [Submit a plugin](https://forms.gle/kAtqbz25WWVU88Vt9) form. To report a listed plugin, use [Report a plugin](https://forms.gle/ciwifu6R62FmUgBB7).

---

## Daily availability check

The six currently live-verified SDK items are re-checked daily. The workflow dispatches the check to a private Realme 7 checker and publishes sanitized results on the [SDK availability page](https://animesh-varma.github.io/Aetherion-SDK/) and in the [reports](https://github.com/Animesh-Varma/Aetherion-SDK/tree/master/reports). A failed check, failed sign-in or unreachable device never marks items broken or replaces the last good report; it sends a failure alert instead.

---

## Privacy and limits

- Your session, device keys and settings stay on your phone. There is no Aetherion server collecting them.
- Plugin secrets are encrypted with Android Keystore, removed when you disable or uninstall the plugin, and the Logs tab hides sensitive values.
- **Only install plugins you trust.** Plugins run in a restricted in-process Python sandbox (AST validation and runtime allowlists), not as separate OS processes. **Reviewed** on the Hub means the plugin is looked over and listed by the maintainer — it is not a security audit.
- Background auto-sync is experimental and subject to Android battery and background limits.
- Euterpe's on-by-default Last.fm fallback reads a volunteer community feed (`lfm.xiffy.nl`), not an official Last.fm API, so it can lag or go offline. Local now-playing requires audible music and switches to the idle Note two minutes after playback stops.
- The platform's terms and underlying protocol can change. This is an early preview, so keep a backup of anything important and use an account you can afford to test with.

---

## License

Copyright (C) 2026 Animesh Varma. Aetherion is licensed under **GPL-3.0-or-later** — see the `LICENSE` file in each repository. Aetherion-app also includes third-party components; see its `THIRD-PARTY-NOTICES.md`.

---

## Contact

If you have questions, ideas, or want to help:

Email: `animesh_varma@protonmail.com`

**Note:** I am a high school student building this project in my spare time. This is my first real attempt at a local-first Instagram client and plugin ecosystem, so it's an ongoing learning process — there will be mistakes and rough edges. Contributors, pull requests, plugin ideas and general advice are always more than welcome!
