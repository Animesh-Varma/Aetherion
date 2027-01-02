# AETHERION

**Open-source, local-first Instagram client for Android.**

[![Version](https://img.shields.io/badge/Version-v0.0.1%20Preview-blue?style=flat-square)](https://github.com/Animesh-Varma/Aetherion-app/releases)
[![Download APK](https://img.shields.io/badge/Download-APK-brightgreen?style=flat-square&logo=android&logoColor=white)](https://github.com/Animesh-Varma/Aetherion-app/releases)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg?style=flat-square)](https://github.com/Animesh-Varma/Aetherion/blob/main/LICENSE)

Aetherion is an Android client for Instagram, built in the open. It talks to Instagram straight from your phone and keeps your session on the device — there's no Aetherion account, no cloud backend, and no server sitting between you and the app.

The project starts with a focused core, but this isn't meant to stay a narrow slice of Instagram. The app is built around a plugin runtime and SDK so more of the client can be added over time without making the core harder to trust or use.

> [!NOTE]
> **Status:** public **v0.0.1 (Hedgehog)** preview. Expect rough edges while it's early. Use accounts and devices you control, and follow the platform's terms.
>
> **2FA:** accounts with two-factor authentication are not currently supported.
>
> Aetherion is an independent project, not affiliated with, authorized by, or endorsed by Meta Platforms, Inc. or Instagram. Instagram is a trademark of its owner. This is an unofficial client for personal use, provided as-is and at your own risk.

---

## Repositories

This repo is the front door. The actual code lives in three places:

| Repository | What it contains |
|---|---|
| [Aetherion-app](https://github.com/Animesh-Varma/Aetherion-app) | The Android client: profile screen, write path, plugin runtime and logs. |
| [Aetherion-SDK](https://github.com/Animesh-Varma/Aetherion-SDK) | The Python SDK, plugin contract, UI schema, local plugin tools and daily availability reports. |
| [Aetherion-hub](https://github.com/Animesh-Varma/Aetherion-hub) | Plugin manifests, bundles, READMEs, logos and the static [Hub storefront](https://animesh-varma.github.io/Aetherion-hub/). |

---

## Try it

1. Download the signed APK from [Aetherion-app releases](https://github.com/Animesh-Varma/Aetherion-app/releases/tag/v0.0.1).
2. Install it on an Android 10+ device.
3. Sign in with a test account, or choose **Preview demo UI** to browse offline first.
4. Open **Plugins → Hub**, read a plugin's permissions, and install it with consent.

---

## Screenshots

| Profile (demo data) | Plugin Hub | Install consent |
|---|---|---|
| <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/profile.png" width="220" alt="Profile screen with demo data"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/hub.png" width="220" alt="Plugin Hub list"> | <img src="https://raw.githubusercontent.com/Animesh-Varma/Aetherion-app/master/docs/screenshots/consent.png" width="220" alt="Plugin install consent permissions"> |

---

## Plugins

The app ships with no plugins built in. Open **Plugins → Hub** in the app to browse what's listed on the Aetherion Hub, read what a plugin does and what permissions it asks for, then install it with explicit consent.

You can also add a local `.py` plugin yourself from the app with **Add plugin**. Local plugins are marked **Unofficial** and won't update through the Hub (the Hub doesn't have their source).

To build a plugin, start with the [Aetherion-SDK README](https://github.com/Animesh-Varma/Aetherion-SDK#readme). To list a plugin on the Hub, open a pull request to [Aetherion-hub](https://github.com/Animesh-Varma/Aetherion-hub) (preferred — see the [PR template](https://github.com/Animesh-Varma/Aetherion-hub/blob/master/.github/PULL_REQUEST_TEMPLATE.md); contributors are credited on the Hub repository) or use the [Submit a plugin](https://forms.gle/kAtqbz25WWVU88Vt9) form. To report a listed plugin, use [Report a plugin](https://forms.gle/ciwifu6R62FmUgBB7).

---

## Daily availability

The live-verified SDK items are re-checked daily. The workflow dispatches the check to a private device checker and publishes sanitized results on the [SDK availability page](https://animesh-varma.github.io/Aetherion-SDK/) and in the [reports](https://github.com/Animesh-Varma/Aetherion-SDK/tree/master/reports). An outdated or skipped check likely means the device was unreachable and the checks could not be made; rest assured, it sends an alert to maintainers to check the issue.

---

## Privacy, limits and suggestions

- Your session, device keys and settings stay on your phone. There is no Aetherion server collecting them.
- Plugin secrets are encrypted with Android Keystore, removed when you disable or uninstall the plugin, and the Logs tab hides sensitive values.
- **Only install plugins you trust.** Plugins run in a restricted in-process Python sandbox (AST validation and runtime allowlists), not as separate OS processes. **Reviewed** on the Hub means the plugin was looked over for safety before listing. It is not a guarantee and does not prevent mistakes or negligence by plugin authors or users — always check the permissions a plugin requests and do your own diligence.
- The platform's terms and underlying protocol can change. This is an early preview, so keep a backup of anything important and use an account you can afford to test with.

---

## Coming in v0.1.0

Planned for v0.1.0 — details may change:

- Two-factor authentication (2FA) account sign-in support.
- A dynamic native warm-up engine with configurable warm-up steps and per-action compatibility rules.
- More live-verified SDK protocol items from the planned list.
- Support for different licenses on plugins.
- Hub-owned signing and allowlist verification for plugin metadata and bundles.
- Support for plugin-supplied custom UI widgets.
- "What's new" notes/messages for plugin updates.
- App version check for plugins.
- An IzzyOnDroid release.

---

## Contact

Have something to say?

Email: `animesh_varma@protonmail.com`

Mirror: [codeberg.org/animesh_varma/Aetherion](https://codeberg.org/animesh_varma/Aetherion)

**Note:** I am a high school student building this project in my spare time. This is my first real attempt at a client and plugin ecosystem, so it's an ongoing learning process — there will be mistakes and rough edges. Contributors, pull requests, plugin ideas and general advice are always more than welcome!
