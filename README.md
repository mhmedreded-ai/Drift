# Drift

> *Unofficial open-source companion app for syncing local Markdown/Obsidian vaults. Not affiliated with Obsidian.*

**Drift** is an open-source Android companion app designed to unify the full configuration surface of **Syncthing-Fork** and **ViscousPot/GitSync** into a single **Google Pixel / Material You** experience for local Markdown and Obsidian vaults.

> **Status:** Planning & Foundation — no Android/Kotlin/Gradle source code has been written yet. This repository currently holds the architecture, roadmap, legal notices, and project log.

---

## Why Drift?

Running hybrid vault sync on Android today typically requires installing, configuring, and babysitting two separate apps (**Syncthing-Fork** for real-time P2P sync and **GitSync** for Git history/backup), while manually maintaining `.stignore` rules and Android storage/battery exemptions so `.git` never gets corrupted.

**Drift** consolidates both workflows into one cohesive app:

- **1-to-1 Settings Parity:** Full settings coverage mapped from `Syncthing-Fork` (`researchxxl/syncthing-android`) and `ViscousPot/GitSync` (audited in `SETTINGS_INVENTORY.md` during Phase 0).
- **Hybrid Dual-Engine Sync:**
  - **Syncthing (P2P):** Real-time local/peer-to-peer sync of the full vault (Markdown notes, attachments, plugins, and themes) while automatically excluding `.git` and transient workspace/cache files.
  - **Git (`JGit` + `WorkManager`):** Scheduled and on-demand versioned backup/archiving with safe `fetch` / `rebase --autostash`, conflict protection, and Android FUSE (`filemode = false`) safety.
- **Google Pixel / Material You UI:** Material 3 with Dynamic Color across **4 clean tabs**:
  1. `Home` — Live sync status, quick actions, health warnings, and last run summaries.
  2. `Vault` — Vault selection, automatic `.stignore` management, folder diagnostics, and conflict inspector.
  3. `Syncthing` — Complete Syncthing-Fork settings surface (folders, devices, run conditions, discovery, API/service controls; embedded native binary in `v2`).
  4. `Git` — Complete GitSync settings surface (repository, auth, sync schedule, commit/rebase behavior, ignore rules, and logs).
- **Adaptive Layouts (`WindowSizeClass`):** Designed to scale smoothly across phones, foldables, and high-refresh tablets (e.g., Honor MagicPad 2 3K 144Hz) in both portrait and landscape orientations.
- **Built-in ADB Support:** Helper flows for diagnostics, permissions (e.g., `MANAGE_EXTERNAL_STORAGE`), battery-optimization whitelisting, and automated setup workflows.
- **GitHub Actions CI/CD:** Automated APK builds and multi-ABI emulator/smoke testing matrix (`arm64-v8a`, `armeabi-v7a`, `x86_64`).

---

## Planned Architecture

```mermaid
flowchart LR
    U["Drift Android App (Material You: Home / Vault / Syncthing / Git)"]
    V["Local Vault Storage (Markdown, Assets, .obsidian, .stignore)"]
    S["Syncthing Engine (v1 Companion -> v2 Native libsyncthingnative.so)"]
    G["Git Engine (JGit + WorkManager)"]
    A["Built-in ADB Helpers (Diagnostics & Permissions)"]
    P["Peer Devices (Laptop / Tablet / Phone)"]
    R["Remote Git Repo (GitHub / GitLab / Self-hosted)"]

    U --> V
    U --> S
    U --> G
    U --> A
    S <-->|"Real-time P2P (excl. .git & cache)"| P
    G <-->|"Versioned Backup (fetch / rebase / push)"| R
    V --- S
    V --- G
```

---

## Roadmap

See [ROADMAP.md](./ROADMAP.md) for the full phase breakdown:

- **Phase 0:** Real 1-to-1 settings audit (`SETTINGS_INVENTORY.md`) of `Syncthing-Fork` and `ViscousPot/GitSync`.
- **Phase 1 (`v1`):** Material You 4-tab UI (`Home`, `Vault`, `Syncthing`, `Git`), automatic `.stignore`, `JGit` + `WorkManager`, built-in ADB helpers, and GitHub Actions APK builds.
- **Phase 2 (`v2`):** Direct in-app embedding of `libsyncthingnative.so`.
- **Final Phase:** Adaptive layout optimization (`WindowSizeClass` across phones and 3K 144Hz tablets) and multi-ABI matrix testing (`arm64-v8a`, `armeabi-v7a`, `x86_64`) via GitHub Actions.

---

## Repository Contents

- [`README.md`](./README.md) — Project overview, disclaimer, architecture, and policies.
- [`ROADMAP.md`](./ROADMAP.md) — Detailed phased implementation and testing plan.
- [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) — Open-source attributions, licenses, and non-affiliation notice.
- [`PROJECT_LOG.md`](./PROJECT_LOG.md) — Chronological record of project decisions, changes, and troubleshooting.
- [`.gitignore`](./.gitignore) — Standard Android/Kotlin/Gradle ignore rules to keep builds and secrets out of Git.

---

## Build & Secrets Policy

There is no runnable Android project yet; build commands and CI workflows will be added in **Phase 1 (`v1`)**.

No secrets, API keys, OAuth tokens, or signing keystores are ever committed to this repository. Future local and CI configuration will use variable names only, stored locally (e.g., `local.properties` / `keystore.properties`) or in GitHub Actions Secrets:

- `KEYSTORE_BASE64` — Base64-encoded Android release keystore for CI signing.
- `KEYSTORE_PASSWORD` — Password for the release keystore.
- `KEY_ALIAS` — Signing key alias inside the keystore.
- `KEY_PASSWORD` — Password for the signing key alias.
- Runtime credentials (per-device Syncthing REST API key, GitHub OAuth / personal access tokens) stay strictly on-device in encrypted app storage.

---

## Legal & Third-Party Notices

See [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) for license obligations covering Syncthing (`MPL-2.0`), Eclipse JGit (`EDL-1.0`), and prior-art references (`Syncthing-Fork`, `ViscousPot/GitSync`).

*Unofficial open-source companion app for syncing local Markdown/Obsidian vaults. Not affiliated with Obsidian.*
