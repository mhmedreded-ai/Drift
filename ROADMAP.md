# Drift — Roadmap

> *Unofficial open-source companion app for syncing local Markdown/Obsidian vaults. Not affiliated with Obsidian.*

This roadmap outlines the phased path from project foundation to a resilient, multi-device, multi-ABI Android release.

---

## Phase 0 — Complete Settings Inventory (`SETTINGS_INVENTORY.md`)

**Goal:** Guarantee zero missing controls before writing Android UI or engine code.

- Perform a real, source-backed 1-to-1 audit of all settings, options, categories, and defaults in:
  - **Syncthing-Fork** (`researchxxl/syncthing-android`)
  - **ViscousPot/GitSync**
- Record every setting in `SETTINGS_INVENTORY.md` with:
  - Source app & exact setting/key name.
  - Default value, valid range/options, and behavioral notes.
  - Target placement inside Drift's 4-tab Material You UI (`Home`, `Vault`, `Syncthing`, `Git`).
  - Phase tag (`v1` vs `v2` native engine).

**Exit Criteria:** Approved `SETTINGS_INVENTORY.md` covering 100% of targeted settings from both apps.

---

## Phase 1 (`v1`) — Material You UI + Core Hybrid Sync

**Goal:** Ship a usable, reliable first release unifying both workflows with automatic safety guards and automated APK builds.

- **Material You 4-Tab UI (Google Pixel Style):**
  - `Home` — Unified sync health dashboard, quick actions, conflict alerts, and activity timeline.
  - `Vault` — Local vault management, automatic `.stignore` editor/verifier, storage permission checks, and folder diagnostics.
  - `Syncthing` — Full Syncthing-Fork settings parity and service/API integration.
  - `Git` — Full GitSync settings parity backed by Drift's embedded Git engine.
- **Automatic `.stignore` Management:**
  - Generate, verify, and safely repair `.stignore` rules before enabling full-vault Syncthing sync.
  - Default exclusions protect `.git`, `.obsidian/workspace.json`, `.obsidian/workspace-mobile.json`, `.obsidian/workspace*.json`, `.obsidian/cache`, and `.trash`.
- **Embedded Git Engine (`JGit` + `WorkManager`):**
  - On-demand and scheduled background sync via `WorkManager` (with OEM battery-killer resilience notes and retry/backoff policies).
  - Conflict-safe workflow: `fetch` → `rebase --autostash` → `commit` → `push`, with safe abort and user-visible conflict reporting.
  - Android FUSE storage hardening (`filemode = false`, guaranteed `.git/objects/pack` and `.git/objects/info` directories).
- **Built-in ADB Support:**
  - In-app guided diagnostics and ADB helper utilities for granting `MANAGE_EXTERNAL_STORAGE`, applying battery-optimization whitelists (`deviceidle`), and verifying sync state.
- **GitHub Actions CI/CD (APK Builds):**
  - Automated build pipeline producing debug and signed release APKs on tags/pushes using GitHub Actions Secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).

**Exit Criteria:** Working `v1` APK built by GitHub Actions with full 4-tab UI, automatic `.stignore`, reliable `JGit`/`WorkManager` sync, and built-in ADB helpers.

---

## Phase 2 (`v2`) — Native Syncthing Embedding (`libsyncthingnative.so`)

**Goal:** Remove the dependency on a separate Syncthing-Fork app by bundling Syncthing directly inside Drift.

- Compile/package `libsyncthingnative.so` cleanly inside Drift for supported Android ABIs.
- Manage the native Syncthing process lifecycle (foreground service, pause/resume run conditions, graceful shutdown, crash recovery) directly from Drift.
- Maintain full `config.xml` and local HTTPS REST API compatibility with standard Syncthing peers (desktop Linux/Windows/macOS and Android).
- Ensure strict **MPL-2.0** source availability and attribution compliance (see `THIRD_PARTY_NOTICES.md`).

**Exit Criteria:** Self-contained `v2` APK running both native Syncthing and `JGit` seamlessly inside Drift without requiring an external Syncthing-Fork installation.

---

## Final Phase — Optimization & Multi-Device / Multi-ABI Testing

**Goal:** Ensure polished ergonomics across form factors and eliminate architecture- or update-specific crashes.

### 1. Adaptive Layout Optimization (`WindowSizeClass`)
- Refactor/tune all 4 tabs and secondary screens using Jetpack Compose `WindowSizeClass` (Compact / Medium / Expanded).
- Verify smooth rendering, proper navigation chrome (bottom bar vs navigation rail/pane), touch/stylus usability, and orientation handling in both **portrait** and **landscape** across:
  - Standard and compact Android phones.
  - Foldables and split-screen / multi-window modes.
  - Large high-resolution, high-refresh tablets (e.g., **Honor MagicPad 2** — `3000×1920`, 3K, `144Hz`).

### 2. Multi-ABI Support & GitHub Actions Test Matrix
- Explicitly build, package, and validate APKs across:
  - `arm64-v8a` (modern phones and tablets, including Honor MagicPad 2)
  - `armeabi-v7a` (legacy 32-bit ARM devices)
  - `x86_64` (emulators, ChromeOS/desktop Android environments)
- Run a **GitHub Actions Test Matrix** (ABI × Android API / emulator smoke & instrumentation tests) on pull requests and release builds to catch:
  - Missing or mismatched native `.so` libraries (`UnsatisfiedLinkError`).
  - Upgrade/migration regressions and startup crashes.
  - Layout overflow or rendering issues across device profiles.

**Exit Criteria:** Verified adaptive UI across phone/tablet profiles (portrait & landscape) and green multi-ABI GitHub Actions test matrix across `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
