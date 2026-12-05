# Product Intent & Feature Map (`PRODUCT.md`)
> Permanent source of truth for Cloud Manager's user intent, six active features, non-goals, and deferred wishlist, with every feature linked to architecture and a real verification anchor. *(Implementation code anchors live in `docs/ARCHITECTURE.md`.)*

## 1. Core Vision & User Experience Intent
* **What This App Does (Plain English):** Cloud Manager pools multiple Google Drive and Mega.nz accounts into one virtual catalog, routes incoming files deterministically, runs two-way phone delta sync over Wi-Fi (Syncthing LAN-Only + opt-in Browser QR Drop-Zone) and Wireless/USB ADB, archives videos to private YouTube playlists, and exposes an authenticated `127.0.0.1:59432` backplane plus Kopia block-delta snapshots for custom Windows apps.
* **How It Must Feel to Use:** Instant and zero-freeze. Local FTS5 browsing resolves from SQLite WAL without waiting on cloud APIs, telemetry streams at `<= 5 Hz` only while a UI tab is connected, and the Material 3 UI keeps full Light/Dark/System parity with WCAG AA contrast.
* **Custom Code Policy:** Custom code stays strictly in Go and TypeScript/JavaScript. External OSS tools (`Rclone`, unmodified upstream `Syncthing`, `Kopia`, `ADB`, `SQLite 3`) run as Job-Object-supervised adapters rather than being reimplemented.
* **Design Targets (Not Measured Guarantees):** The virtualized explorer targets 50,000+ catalog rows at 60 FPS, and local FTS5 search targets sub-5 ms responses. The implementation uses `@tanstack/virtual-core` virtualization and SQLite FTS5; actual numbers depend on hardware and catalog shape.
* **Build Status:** Implemented (Phases 1–4 + per-user Inno Setup installer complete) across the Go daemon, TypeScript/Vite UI, Win32 tray, CLI/MCP, and GitHub Actions CI.

## 2. Active Features (Do Not Break)

### Multi Cloud Storage Pooling
Pools Google Drive (two-way `bisync`) and Mega.nz (Append/Archive via `hasher`) into one catalog with quota monitoring and a Cross-Account Duplicate Inspector.
* **User Intention (Non-Negotiable):** Connect multiple Google Drive and Mega accounts simultaneously, monitor individual and pooled gigabyte quotas, browse files in one catalog, and reclaim duplicate storage across accounts.
* **Visual / UI Behavior:** Sidebar `+ Connect` opens the account modal for Google Drive, Mega, or YouTube; account cards show quota and health; the Backplane view shows cross-account duplicates and a 30-day tombstone quarantine queue.
* **Verified By:** `internal/db/db_test.go` :: `TestYouTubeQuotaAndSoftDeleteTombstone`, `internal/server/server_test.go` :: `TestSecurityBoundariesHostOriginBearerAndAppBackplane`, `cloud-manager pool quota --json`

### Smart Routing Rule Engine
Dispatches files through priority-ordered rules with a safe Dry-Run Simulator, 500 MiB quota spillover, and day/night bandwidth caps.
* **User Intention (Non-Negotiable):** Route files automatically by origin folder, extension, or size; test rule behavior safely before committing; spill gracefully when an account nears capacity; throttle transfers by schedule.
* **Visual / UI Behavior:** The Routing view (`Ctrl+2`) lists priority `ASC` rules with `first-match-wins`, a Show/Hide rule creator, and a drag-and-drop or accessible file-picker simulator that previews the chosen account and spillover.
* **Verified By:** `internal/routing/router_test.go` :: `TestPriorityOrderingAndQuotaSpillover`, `cloud-manager route test lecture.mp4 --origin recordings --size 52428800 --json`

### Phone Media Delta Sync WiFi And ADB
Runs two-way phone folder delta sync across images, videos, PDFs, Markdown, Obsidian, and GaussBoard via Syncthing LAN-Only, Wireless/USB ADB, and an opt-in Browser QR Drop-Zone.
* **User Intention (Non-Negotiable):** Click Sync over Wi-Fi or USB to inspect new, changed, and conflicting media without multicast discovery failures, and push files both ways; Obsidian and GaussBoard changes must re-index in RAG Manager immediately.
* **Visual / UI Behavior:** The Phone view (`Ctrl+3`) shows Syncthing folder cards with Scan/Pause/Resume, a RAG Manager webhook indicator, ADB QR pairing plus MediaStore delta scan, and the `:53317` drop-zone toggle with its 6-digit PIN.
* **Verified By:** `internal/adapters/syncthing/syncthing_test.go` :: `TestSyncthingLANOnlyAndClickToSyncControls`, `internal/adapters/adb/adb_test.go` :: `TestADBCRLFMediaStoreDeltaAndQR`, `internal/adapters/lanqr/server_test.go` :: `TestLANQRDisabledByDefaultAndRoundTripUploadDownload`, `internal/ingest/pipeline_test.go` :: `TestConflictPreservationAndRAGManagerWebhook`

### YouTube Private Video Pipeline
Streams 16 MiB video chunks to private YouTube playlists with persisted resume URIs and a Pacific Time quota ledger.
* **User Intention (Non-Negotiable):** Archive screen recordings and videos directly to private YouTube playlists without exhausting cloud storage or breaking uploads on network interruption.
* **Visual / UI Behavior:** The YouTube view (`Ctrl+4`) shows the queued jobs table, `16 MiB` chunk progress, forced `privacyStatus=private`, and the Pacific Time daily quota bar (`9,600 / 10,000`).
* **Verified By:** `internal/adapters/youtube/uploader_test.go` :: `TestPrivateResumableUploadChunkResumeAndPTQuota`, `cloud-manager youtube quota --json`

### Localhost App Backplane API
Provides the authenticated `127.0.0.1:59432` HTTP + `/mcp` backplane, `--json` CLI, `cloud-manager://` URI, `VACUUM INTO` snapshots, Kopia app snapshots, tray lifecycle, and one-command self-upgrade.
* **User Intention (Non-Negotiable):** Let custom `.exe` and Pentagram apps push/pull state over loopback or CLI/MCP without bundling cloud SDKs, keep large app directories deduplicated, and run silently at Windows sign-in with near-zero idle CPU.
* **Visual / UI Behavior:** The Backplane view (`Ctrl+5`) shows `:59432`/`/mcp` status, `VACUUM INTO` and Kopia snapshot tables, redacted live telemetry logs, and lifecycle actions; the tray menu opens the dashboard, toggles the LAN drop-zone, and quits.
* **Verified By:** `internal/server/server_test.go` :: `TestSecurityBoundariesHostOriginBearerAndAppBackplane`, `internal/db/db_test.go` :: `TestLiveSQLiteVacuumIntoSnapshot`, `internal/cli/cli_test.go` :: `TestCLIJSONContractAndExitCodes`, `internal/tray/tray_windows_test.go` :: `TestLoadCustomTrayIcons`, `internal/security/job_windows_test.go` :: `TestWindowsJobObjectKillsChildrenOnClose`

### Virtualized File Explorer GUI
Renders the SQLite catalog in a virtualized Material 3 table with filter chips, keyboard-first navigation, Space Quick-Look, theme/density controls, and live transfer progress.
* **User Intention (Non-Negotiable):** Browse and search large catalogs without freezes or theme flashes, see transfer progress instantly, and operate entirely by keyboard when preferred.
* **Visual / UI Behavior:** The Explorer (`Ctrl+1`) offers a virtualized table, pool filter chips + Reset, sortable columns, Pause/Resume on live progress cards, `Space` Quick-Look, and a `Comfortable`/`Compact` density toggle. Global overlays include a type-to-filter command picker (`Ctrl+K`), a shortcut cheat-sheet (`?`), and autofocused `Cancel` on destructive dialogs.
* **Verified By:** `web/tests/ui.test.ts` :: `contrastRatio`, `web/tests/ui.test.ts` :: `relativeLuminance`, `cd web && npm test`

## 3. Non-Goals & External API Constraints
* **No Custom Android App-Data Sync:** Bidirectional syncing of private Android app-internal databases is out of scope.
* **Google Photos Library API (Archived / Blocked):** Restricted by Google on March 31, 2025 to app-created media only; phone photos route to Mega/Google Drive pools instead.
* **No Kernel Drivers in v1:** Virtual drive mounting is deferred to the wishlist rather than shipping a kernel-mode component early.

## 4. Planned Features & App-Merge Wishlist

### Portable Electron Shell Wrapper
Optional post-v1 Electron portable `.exe` shell wrapping the existing local TypeScript UI without a backend rewrite.
* **User Intention:** Keep v1 lean via the local browser UI + System Tray, while preserving the option to wrap the same UI in a dedicated Electron window later.

### Virtual Drive Mount WinFsp
Optional post-v1 Windows drive-letter mounting via WinFsp + Rclone VFS once the core sync pipelines are battle-tested.
* **User Intention:** Browse pooled cloud storage in Windows File Explorer without adding kernel-driver complexity to v1.
