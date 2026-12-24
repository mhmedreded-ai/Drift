# Third-Party Notices & Legal Disclaimers

## Non-Affiliation Disclaimer

> *Unofficial open-source companion app for syncing local Markdown/Obsidian vaults. Not affiliated with Obsidian.*

"Obsidian" is a trademark of Dynalist Inc. Drift is an independent, unofficial community project and is not endorsed by, sponsored by, or affiliated with Obsidian / Dynalist Inc.

---

## Open-Source Components & Prior Art

### 1. Syncthing & Syncthing-Fork (`MPL-2.0`)
- **Projects:**
  - Syncthing — https://github.com/syncthing/syncthing
  - Syncthing-Fork (`syncthing-android`) — https://github.com/researchxxl/syncthing-android
- **License:** Mozilla Public License 2.0 (`MPL-2.0`) — https://www.mozilla.org/en-US/MPL/2.0/
- **Usage & Compliance Notes:**
  - Phase 0 references Syncthing-Fork's settings model for 1-to-1 parity mapping.
  - Phase 2 (`v2`) plans to bundle `libsyncthingnative.so` inside Drift. Any distribution of `MPL-2.0`-licensed binaries or modified `MPL-2.0` source files will preserve copyright notices and make the corresponding `MPL-2.0` source code and build instructions publicly available in accordance with the license.

### 2. Eclipse JGit (`EDL-1.0`)
- **Project:** Eclipse JGit — https://www.eclipse.org/jgit/
- **License:** Eclipse Distribution License v1.0 (`EDL-1.0`, BSD 3-Clause style) — https://www.eclipse.org/org/documents/edl-v10.php
- **Usage & Compliance Notes:**
  - Planned embedded Git engine for Phase 1 (`v1`) and later, paired with Android `WorkManager`.
  - Redistribution in source or binary form will retain JGit's copyright notice, license conditions, and disclaimer.

### 3. ViscousPot/GitSync (Reference & Prior Art)
- **Project:** GitSync — https://github.com/ViscousPot/GitSync
- **Usage Notes:**
  - Referenced for feature design and 1-to-1 settings parity planning (`SETTINGS_INVENTORY.md`) so users migrating from GitSync find equivalent controls and scheduling options in Drift's `Git` tab.
  - If any code or assets are ever directly incorporated in future phases, the original repository's license terms and attribution notices will be verified and appended here prior to inclusion.
