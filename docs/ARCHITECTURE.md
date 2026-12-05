# System Architecture & Visual Flows (`ARCHITECTURE.md`)
> Single living visual map of Cloud Manager, why each tool was chosen, the canonical implementation code anchors, color-coded subsystem flows, and safe extension recipes. *(Build and test commands live in root `AGENTS.md`.)*

## 1. High-Level Visual System Map
* **Plain-English Overview:** A single Go daemon serves the embedded Material 3 browser UI and an authenticated loopback API. Phone transfers, cloud accounts, app snapshots, and uploads all converge on one SQLite catalog and one routing engine. External tools such as Rclone, Syncthing, ADB, and Kopia run as supervised child processes rather than custom reimplementations.

```mermaid
flowchart TB
    classDef uiNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef coreNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef secNode fill:#b45309,stroke:#78350f,color:#ffffff
    classDef adapterNode fill:#6d28d9,stroke:#4c1d95,color:#ffffff
    classDef targetNode fill:#334155,stroke:#0f172a,color:#ffffff

    subgraph UI["TypeScript Browser UI + Go System Tray"]
        EXP["Virtual Explorer + Quick-Look + Density"]:::uiNode
        RULES_UI["Routing Editor + Dry-Run Bench"]:::uiNode
        MEDIA_UI["Phone Sync: Syncthing / ADB / QR"]:::uiNode
        YT_UI["YouTube Private Pipeline Monitor"]:::uiNode
    end

    subgraph Core["Go Core Daemon"]
        AUTH["Security Guard: Bearer, Origin 403, Host, Path Jail"]:::secNode
        BACKPLANE["Loopback HTTP / SSE / MCP on 127.0.0.1:59432"]:::coreNode
        SQL[("SQLite WAL + FTS5 Catalog")]:::coreNode
        RULE_ENG["Router, Quota Spillover, Scheduler & Dedup"]:::coreNode
        INGEST["Unified SHA-256 Ingestion + RAG Webhook"]:::coreNode
    end

    subgraph Adapters["Job-Object Supervised Adapters"]
        ST["Upstream Syncthing LAN-Only"]:::adapterNode
        LAN_QR["Browser QR Drop-Zone :53317 (OFF by default)"]:::secNode
        ADB["Wireless QR / USB ADB"]:::adapterNode
        YT_CLIENT["Go YouTube SDK Uploader"]:::adapterNode
        KOPIA["Kopia CLI Bridge"]:::adapterNode
        RCLONE["rclone rcd on 127.0.0.1:0"]:::adapterNode
    end

    subgraph Targets["Devices, Ecosystem & Cloud Targets"]
        PHONE["Android Phone"]:::targetNode
        EXE_CLIENTS["Custom .EXE Apps + RAG Manager :27130"]:::targetNode
        YT_CLOUD["YouTube Private Playlists"]:::targetNode
        GDRIVE["Google Drive Remotes"]:::targetNode
        MEGA["Mega.nz Remotes"]:::targetNode
    end

    UI <-->|Bearer + 5 Hz SSE| AUTH
    EXE_CLIENTS <-->|HTTP :59432 + Bearer| AUTH
    AUTH -->|after guard| BACKPLANE
    BACKPLANE <-->|read/write catalog| SQL
    BACKPLANE -->|dispatch rules| RULE_ENG
    BACKPLANE -->|large app folders| KOPIA
    KOPIA -->|snapshot storage| RCLONE
    PHONE <-->|LAN TCP/QUIC via QR| ST
    PHONE <-->|HTTPS TLS + PIN| LAN_QR
    PHONE <-->|Wireless QR or USB| ADB
    ST -->|delta files| INGEST
    LAN_QR -->|uploaded files| INGEST
    ADB -->|pulled files| INGEST
    INGEST -->|upsert catalog| SQL
    INGEST -->|queue routing| RULE_ENG
    INGEST -.->|Obsidian / GaussBoard| EXE_CLIENTS
    RULE_ENG -->|videos| YT_CLIENT
    RULE_ENG -->|pooled files| RCLONE
    YT_CLIENT -->|OAuth2 resumable| YT_CLOUD
    RCLONE <-->|Google REST API| GDRIVE
    RCLONE <-->|hasher + pool crypto| MEGA

    subgraph Legend["Legend (Color Guide)"]
        L1["Blue = TypeScript UI"]:::uiNode
        L2["Teal = Go Core, SQLite & Routing"]:::coreNode
        L3["Amber = Security Guards"]:::secNode
        L4["Purple = OSS Adapters"]:::adapterNode
        L5["Slate = Devices & Cloud Targets"]:::targetNode
    end
```

## 2. Tech Stack & Why We Chose It

| Layer | Tool / Library | Plain-English Reason Why |
| :--- | :--- | :--- |
| Host / Daemon | Go 1.24, zero CGO | One static binary serves the UI, API, tray, and CLI; Ubuntu CI can cross-compile Windows executables without MinGW. |
| Frontend UI | TypeScript 5.7 + Vite 6 + `@tanstack/virtual-core` + `lucide` | Strict typing, fast builds, virtualized rows for large catalogs, and one consistent SVG icon set. |
| Local Catalog | `modernc.org/sqlite` (WAL + FTS5) | Pure-Go SQLite keeps offline search fast and avoids a C toolchain on CI. |
| Multi-Cloud Pool | Rclone `>= v1.66` (`rcd`, `union`, `hasher`) | Mature provider coverage and Mega workarounds without writing cloud SDKs. |
| Phone Sync | Unmodified upstream Syncthing, ADB, opt-in HTTPS QR zone | Two-way block deltas, zero-app USB access, and ad-hoc browser transfers without a custom Android app. |
| App Snapshots | SQLite `VACUUM INTO` + Kopia CLI | Consistent live-DB extraction plus FastCDC block-delta snapshots for large app folders. |
| Video Archive | Official Go YouTube Data API v3 SDK | Private resumable uploads with real quota accounting. |
| Windows Shell | Win32 `x/sys/windows`, Win32 NotifyIcon, Inno Setup | Native tray, DPAPI secrets, Job Objects, and a zero-admin per-user installer. |
| CI / Releases | GitHub Actions, GoReleaser-free shell builds | Linux + Windows verification, portable binaries, installer artifacts, and tag-triggered releases. |

## 3. Core Subsystems & Visual Feature Flows

### Security Boundaries And Hardening
Enforces fail-closed loopback authentication, DPAPI-sealed secrets, argv-only subprocesses, path confinement, and atomic no-BOM config writes.
* **Plain-English Walkthrough:** Every UI or app request passes a guard that checks the Host header, Origin, and a constant-time Bearer token before reaching a handler. File paths are sanitized and resolved inside the staging root, secrets are sealed with Windows DPAPI, and child tools are bound to a Job Object so none survive daemon exit.
* **Code Anchors:** `internal/security/security.go` :: `ResolveConfinedPath`, `internal/server/server.go` :: `Daemon.withGuard`, `internal/security/job_windows.go` :: `JobSupervisor`. Full list in `docs/modules/subsystem-details.md`.

### Unified Phone Ingestion WiFi And ADB
Unifies Syncthing LAN-Only, Wireless/USB ADB, and an opt-in Browser QR Drop-Zone into one SHA-256 pipeline with RAG Manager re-indexing.
* **Plain-English Walkthrough:** The user pairs the phone by QR over Wi-Fi, USB, or the opt-in browser drop-zone. Each source presents new or changed files to the shared ingestion pipeline, which hashes them, preserves conflicts, updates SQLite, and pings RAG Manager for knowledge files.

```mermaid
flowchart LR
    classDef wifiNode fill:#0284c7,stroke:#0369a1,color:#ffffff
    classDef adbNode fill:#7c3aed,stroke:#5b21b6,color:#ffffff
    classDef pipeNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef destNode fill:#334155,stroke:#0f172a,color:#ffffff

    ST_SRC["Syncthing LAN-Only (QR Pair + REST)"]:::wifiNode
    QR_SRC["Browser QR Drop-Zone (HTTPS :53317 + PIN)"]:::wifiNode
    ADB_SRC["Wireless QR / USB ADB (MediaStore)"]:::adbNode
    SHA_PIPE["Streaming SHA-256 + Disk Headroom"]:::pipeNode
    SQL_DEDUP[("SQLite Catalog + Conflict Check")]:::pipeNode
    POOL_Q["Smart Router & Rclone Queue"]:::destNode
    RAG_HOOK["RAG Manager :27130"]:::destNode

    ST_SRC <-->|two-way folder delta| SHA_PIPE
    QR_SRC <-->|ad-hoc bidirectional| SHA_PIPE
    ADB_SRC <-->|media + folder pull/push| SHA_PIPE
    SHA_PIPE -->|hashed file| SQL_DEDUP
    SQL_DEDUP -->|queued transfer| POOL_Q
    SQL_DEDUP -.->|Obsidian / GaussBoard| RAG_HOOK

    subgraph Legend["Legend (Color Guide)"]
        LW["Blue = Wi-Fi Delta & QR Transfers"]:::wifiNode
        LA["Purple = Wireless QR & USB ADB"]:::adbNode
        LP["Teal = SHA-256 & Conflict Pipeline"]:::pipeNode
        LD["Slate = Cloud Dispatch & RAG Re-Index"]:::destNode
    end
```

* **Code Anchors:**
  * `internal/adapters/syncthing/syncthing.go` :: `Client`
  * `internal/adapters/syncthing/syncthing.go` :: `Client.EnforceLANOnly`
  * `internal/adapters/syncthing/syncthing.go` :: `Client.TriggerScan`
  * `internal/adapters/syncthing/syncthing.go` :: `Client.PairingQRSVG`
  * `internal/adapters/adb/adb.go` :: `Client`
  * `internal/adapters/adb/adb.go` :: `Client.QueryMediaDelta`
  * `internal/adapters/adb/adb.go` :: `WirelessPairingQR`
  * `internal/adapters/adb/adb.go` :: `SanitizeOutput`
  * `internal/adapters/lanqr/server.go` :: `Server.Enable`
  * `internal/adapters/lanqr/server.go` :: `Server.handleUpload`

### YouTube Resumable Video Pipeline
Streams 16 MiB chunks to private YouTube playlists with persisted session URIs and a Pacific Time daily quota ceiling.
* **Plain-English Walkthrough:** A video job checks the PT quota ledger, opens a resumable session with `privacyStatus=private`, streams fixed-size chunks while saving the session URI, then appends the finished video to the chosen playlist.

```mermaid
flowchart LR
    classDef qNode fill:#b45309,stroke:#78350f,color:#ffffff
    classDef apiNode fill:#be123c,stroke:#881337,color:#ffffff
    classDef dbNode fill:#0f766e,stroke:#115e59,color:#ffffff

    QUEUE["Queued Video Job"]:::dbNode
    LEDGER["Check PT Quota Ledger (cap 9,600)"]:::qNode
    SESSION["POST Resumable Init (private)"]:::apiNode
    CHUNK["Stream 16 MiB Chunks + Save URI"]:::apiNode
    PLAYLIST["Append to Private Playlist"]:::dbNode

    QUEUE -->|dequeue job| LEDGER
    LEDGER -->|units available| SESSION
    SESSION -->|stream chunks| CHUNK
    CHUNK -->|upload complete| PLAYLIST
    LEDGER -->|over cap| DEFER["Defer to PT Midnight"]:::qNode

    subgraph Legend["Legend (Color Guide)"]
        LQ["Amber = Quota Guard & Deferral"]:::qNode
        LA["Rose = Resumable HTTP Session"]:::apiNode
        LD["Teal = Queue, Playlist & SQLite"]:::dbNode
    end
```

* **Code Anchors:**
  * `internal/adapters/youtube/uploader.go` :: `Uploader.ProcessJob`
  * `internal/adapters/youtube/uploader.go` :: `Uploader.QuotaStatus`
  * `internal/adapters/youtube/uploader.go` :: `TodayPT`
  * `internal/db/db.go` :: `Store.AddYouTubeQuota`
  * `internal/db/db.go` :: `Store.GetYouTubeQuota`

### Localhost App Backplane
Authenticated `127.0.0.1:59432` HTTP + `/mcp` accepts `VACUUM INTO` snapshots, Kopia app snapshots, and CLI/MCP calls, with a single-instance tray lifecycle.
* **Plain-English Walkthrough:** Custom apps post a snapshot or folder request to the guarded loopback server. SQLite snapshots are produced with `VACUUM INTO`, large folders go through Kopia, and the daemon exposes `/mcp` tools for automation. The tray starts silently at sign-in, wakes an existing instance, and quits cleanly before upgrades.
* **Code Anchors:** `internal/server/server.go` :: `Daemon.handleAppBackplaneSync`, `internal/cli/cli.go` :: `runUpgrade`, `internal/db/db.go` :: `SnapshotSQLiteFile`. Full list in `docs/modules/subsystem-details.md`.

### Rclone Pool And Catalog Reconciliation
Reconciles Google Drive changes and Mega `hasher` tree diffs into SQLite cursors, tombstones, and duplicate groups with `509` cooldowns.
* **Plain-English Walkthrough:** The rclone supervisor starts a local `rcd` daemon, refreshes quota per account, and reconciles remote changes into the catalog. Google Drive uses change cursors; Mega uses a hasher overlay in Append/Archive mode. Deleted files become tombstones, and identical hashes surface in the Duplicate Inspector.
* **Code Anchors:** `internal/adapters/rclone/rclone.go` :: `Supervisor.ReconcileRemote`, `ValidateSyncMode`, `internal/db/db.go` :: `Store.ListDuplicates`. Full list in `docs/modules/subsystem-details.md`.

### Smart Routing And Quota Spillover
Evaluates priority-ordered rules, reserves quota with a 500 MiB safety floor, spills to the next account, and applies day/night bandwidth caps.
* **Plain-English Walkthrough:** Incoming files are matched against enabled rules in ascending priority order. The first match wins; if the target is near capacity, the tracker spills to another account while preserving the safety floor. The UI simulator runs the same evaluator without moving any data.

* **Visual Flow:** See the routing diagram and full anchor list in `docs/modules/subsystem-details.md`.
* **Code Anchors:** `internal/routing/router.go` :: `Evaluate`, `internal/routing/router.go` :: `matchesRule`, `internal/server/server.go` :: `Daemon.handleRuleSimulate`, `web/src/views/rules.ts` :: `renderRulesView`.

### Virtualized Explorer And Material3 UI
Delivers the keyboard-first Material 3 UI with virtualized rows, FTS5 search, theme/density persistence, dialogs, and accessible live regions.
* **Plain-English Walkthrough:** The UI boots from embedded assets, restores the saved theme before first paint, and renders only visible table rows. Search and filter changes call the local catalog API, while SSE updates the progress card and telemetry strip without touching SQLite on every tick.
* **Shell IDs:** `web/index.html` defines `#connect-account-dialog`, `#live-progress-card`, `#command-dialog`, `#shortcuts-dialog`, `#quick-look-dialog`, and `#confirm-dialog`.
* **Code Anchors:** `web/src/main.ts` :: `bootstrapApp`, `web/src/views/explorer.ts` :: `renderExplorerView`, `web/src/theme.ts` :: `applyTheme`, `internal/telemetry/hub.go` :: `Hub.loop`. Full list in `docs/modules/subsystem-details.md`.

### File Ingestion And RAG Notification
Streams every incoming file through one 128 KB SHA-256 pipeline that checks disk headroom, preserves conflicts, upserts SQLite, and notifies RAG Manager.
* **Plain-English Walkthrough:** The pipeline sanitizes the relative path, checks free space (`incoming * 1.2 + 2 GiB`), and writes to a temp file while hashing. If the incoming revision conflicts with the active catalog entry, it writes a timestamped `.conflict-<host>-<time>` copy instead of overwriting. It then routes, enqueues an optional job, and posts to RAG Manager for Obsidian/GaussBoard knowledge files.
* **Code Anchors:**
  * `internal/ingest/pipeline.go` :: `Pipeline.Ingest`
  * `internal/ingest/pipeline.go` :: `Pipeline.notifyRAGManager`
  * `internal/security/security.go` :: `HasFreeSpaceHeadroom`
  * `internal/db/db.go` :: `Store.HasFileHash`
  * `internal/db/db.go` :: `Store.UpsertFile`
  * `internal/routing/router.go` :: `Evaluate`

### Automated Verification And CI Pipeline
Runs Go + TypeScript verification on Ubuntu and Windows, compiles the per-user installer, and publishes tag-triggered releases.
* **Plain-English Walkthrough:** Linux verifies formatting, vetting, type checks, frontend tests, the embedded UI build, `-race` backend tests, and the zero-CGO Windows cross-build. Windows then runs native Go tests (DPAPI + Job Objects), builds all three executables, smoke-tests the CLI, and compiles `CloudManager-Setup.exe` with Inno Setup. A failed job uploads a patch-ready report artifact.
* **Workflow Files:** `.github/workflows/ci.yml`, `.github/workflows/release.yml`

## 4. Recipes: How to Add New Things Safely
1. **Add a Cloud Provider:** Extend `internal/adapters/rclone/rclone.go` :: `ValidateSyncMode` and `Supervisor.TransferFile`, then add the provider option and filter chip in `web/src/views/explorer.ts` :: `renderExplorerView`.
2. **Add a Routing Predicate:** Extend `internal/routing/router.go` :: `matchesRule`, add a unit test in `internal/routing/router_test.go` :: `TestPriorityOrderingAndQuotaSpillover`, and wire the field in `web/src/views/rules.ts` :: `renderRulesView`.
3. **Add a Backplane Endpoint:** Register it in `internal/server/server.go` :: `Daemon.Handler` (the mux setup) under `Daemon.withGuard`, add the client call in `web/src/api.ts` :: `apiRequest`, and cover it in `internal/server/server_test.go` :: `TestSecurityBoundariesHostOriginBearerAndAppBackplane`.
4. **Add a UI View:** Add it to `NAV_ITEMS` and `switchView` in `web/src/main.ts` :: `switchView`, implement `render<Name>View`, and extend the Vitest coverage in `web/tests/ui.test.ts`.
