# OneHundo

**All your achievements, every platform, one profile.**

OneHundo is an open, minimalist achievement-tracking ecosystem built for modern platforms, classic consoles, decompilations, static recompilations, and native ports—without merging editions or blurring where an unlock came from.

---

### Repositories

| Repository | Description | Stack |
| :--- | :--- | :--- |
| **[`onehundo-protocol`](https://github.com/OneHundoOrg/onehundo-protocol)** | Open ISO C99 integration SDK (`onehundo.h`), `.onehundo` pack schemas, and `onehundo-validate` CLI. | C99 · JSON Schema |
| **[`onehundo-client`](https://github.com/OneHundoOrg/onehundo-client)** | Native desktop app (`eframe`/`egui`), system tray, instant game-launch alerts, and local `onehundod` tracking engine bundled as `OneHundo-x86_64.AppImage`. | Rust · SQLite |
| **[`onehundo-platform`](https://github.com/OneHundoOrg/onehundo-platform)** | Web platform (`onehundo.org`), canonical game/edition catalog, cloud ecosystem sync, 12-locale UI, and desktop OAuth handoff. | TypeScript · Node · PostgreSQL |

---

### Core Principles

* **Editions Stay Separate:** Every release, port, remake, and recompilation is tracked under its canonical game without merging progress across platforms.
* **Transparent Provenance:** Verified cloud and RetroAchievements unlocks stay clearly distinguished from locally observed unlocks (`LOCAL` / `UNVERIFIED`), which carry local provenance and never fake source timestamps.
* **Zero-Terminal Desktop UX:** Download `OneHundo-x86_64.AppImage`, double-click to launch, sign in with one click, and get instant desktop notifications when a supported game starts.
* **Open Integration Protocol:** Any decomp, recomp, or native port can emit non-blocking semantic stats and state observations via `onehundo.h` or declarative `.onehundo` save rules.

---

### Links

* **Platform & Downloads:** [onehundo.org](https://onehundo.org) · [Download Desktop Client](https://onehundo.org/downloads)
* **Changelog:** [onehundo.org/changelog](https://onehundo.org/changelog)
