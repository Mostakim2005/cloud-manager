# Architectural Decisions, Waivers & Landmines (`DECISIONS_AND_TRAPS.md`)
> Records Cloud Manager's locked stack pivots, intentional waivers, who made each choice, and the engineering landmines never to touch. *(Keep 1-line `[TRAP: <Slug>]` pointers in root `AGENTS.md` and implementation anchors in `docs/ARCHITECTURE.md`.)*

## 1. Architectural Decisions, Pivots & Audit Waivers

### AI Friendly Custom Stack And Polyglot OSS Reuse
Locked Go + TypeScript browser UI + Win32 System Tray for all custom code while reusing mature polyglot OSS binaries externally.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected:** Rust + Tauri v2 with NSIS installer — missing local toolchain and heavy AI iteration overhead.
  * **Deferred Post-v1:** Portable Electron `.exe` shell — the UI stays cleanly decoupled so Electron can wrap it later with zero backend rewrite.
  * **Chosen:** Go core daemon (`cmd/cloud-managerd`, `cmd/cloud-manager`, unified `cmd/CloudManager`) + TypeScript browser UI (`web/`) + Win32 tray (`internal/tray`), cross-compiled on GitHub Actions.
* **Visual Pivot Map:**

```mermaid
flowchart LR
    classDef badNode fill:#991b1b,stroke:#7f1d1d,color:#ffffff
    classDef goodNode fill:#0f766e,stroke:#115e59,color:#ffffff

    subgraph Failed["Rejected: Rust + Tauri v2 Custom Core"]
        A1["Rust IPC + Cargo + NSIS"]:::badNode -->|slow iteration| A2["Missing Local Toolchain"]:::badNode
    end
    subgraph Active["Locked: Go Daemon + TypeScript UI + Polyglot OSS"]
        B1["Go Core + TypeScript Browser UI + Tray"]:::goodNode -->|zero-CGO| B2["Portable CI Builds"]:::goodNode
        B3["Rclone / Syncthing / Kopia / ADB"]:::goodNode -->|supervised adapters| B2
    end

    subgraph Legend["Legend (Color Guide)"]
        L1["Red = Rejected Complexity"]:::badNode
        L2["Teal = Locked AI-Maintainable Stack"]:::goodNode
    end
```

* **Scope:** Implemented across `cmd/`, `internal/`, and `web/`.

### Pure Go SQLite And Zero CGO Win32 Tray
Selected `modernc.org/sqlite` and pure-Go `x/sys/windows` syscalls so Ubuntu CI cross-compiles Windows executables and runs `-race` tests without C toolchains.
* **Decision Maker:** Agent - Approved By Human
* **Options Considered:**
  * **Rejected:** `mattn/go-sqlite3` and CGO systray libraries — require MinGW/GCC/GTK headers on Linux runners.
  * **Chosen:** `modernc.org/sqlite` plus `//go:build windows` implementations for Job Objects (`internal/security/job_windows.go`), DPAPI (`internal/security/dpapi_windows.go`), and the Win32 NotifyIcon (`internal/tray/tray_windows.go`).
* **Rationale:** `CGO_ENABLED=0 GOOS=windows GOARCH=amd64` builds cleanly on Ubuntu, while `windows-latest` still runs native DPAPI and Job Object tests.

### Dual Mode WiFi LAN And ADB Phone Sync
Locked unmodified upstream Syncthing (LAN-Only REST), Wireless/USB ADB QR pairing, the opt-in Browser QR Drop-Zone, and the `RAG Manager :27130` webhook, dropping LocalSend.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected:** LocalSend — relies on UDP multicast and cannot inspect two-way folder deltas.
  * **Chosen:** Supervised upstream Syncthing over its local REST API for QR pairing, pause/resume, LAN-only mode, and block-level deltas; ADB for zero-app folder diffing; `:53317` browser drop-zone for ad-hoc transfers; `internal/ingest` notifies RAG Manager for Obsidian/GaussBoard changes.

### Nonce Guarded FOUC Theme Under Strict CSP
Inject a per-request CSP nonce onto the inline FOUC-prevention script while keeping strict CSP and zero theme flash.
* **Decision Maker:** Agent - Approved By Human
* **Options Considered:**
  * **Rejected:** `'unsafe-inline'` scripts — weakens the CSP boundary.
  * **Chosen:** `Daemon.serveIndexWithSession` rewrites `<script data-cm-fouc>` with a fresh CSPRNG nonce and injects `<meta name="cm-session">` on `GET /`.
* **Rationale:** Pre-paint `<meta name="color-scheme">` restoration must run synchronously before first paint, which strict CSP otherwise forbids.

### Hybrid Rclone And YouTube Kopia UI Lock
Implemented Rclone `hasher` Mega Append/Archive, the Go YouTube v3 private resumable uploader, Pentagram CLI/MCP/Kopia contracts, and the Material 3 WCAG AA UI.
* **Decision Maker:** Human
* **Options Considered:**
  * **Chosen:** Rclone `rcd` + `hasher` for cloud transport, a native Go YouTube SDK uploader for private resumable video, Kopia for large app snapshots, and a Material 3 TypeScript UI with WCAG AA contrast.
* **Scope:** Implemented across `internal/adapters/rclone`, `internal/adapters/youtube`, `internal/adapters/kopia`, `internal/cli`, `internal/server`, and `web/`.

### Windowless Tray Auto Start And Per User Inno Installer
Built `CloudManager.exe` with `-H=windowsgui` + `--background`, single-instance browser wake, demand-driven `0%` idle telemetry, `cloud-manager quit`/`upgrade`, and a zero-admin per-user Inno Setup installer.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected:** Console-attached startup and machine-wide MSI — produces a console window and requires UAC elevation.
  * **Chosen:** Windowless tray launcher with `--background`, HKCU `Run` auto-start, Desktop/Start Menu shortcuts, `cloud-manager://` URI registration, and one-command self-upgrade.
* **Rationale:** Regular background usage needs zero-console startup at sign-in, near-zero idle CPU when no UI tab is connected, and effortless updates without elevation.

## 2. Do-Not-Touch Engineering Landmines (Traps)

### Mega Missing ModTime And Remote Hash
NEVER run timestamp-based `rclone bisync` on Mega remotes without Rclone `hasher` (`>= v1.66`).
* **Strict Rule:** **NEVER** enable `bisync` on Mega. Keep Mega pools in Append/Archive mode tracked by local SHA-256 + Rclone `hasher`, and reserve `bisync` (`Changes.list`) for Google Drive.
* **Why This Trap Exists (Plain English):** Mega does not expose reliable modification times or standard remote hashes, so timestamp comparisons see constant drift and re-upload or re-download the same files forever.
* **Protected Code Anchors:**
  * `internal/adapters/rclone/rclone.go` :: `ValidateSyncMode`
  * `internal/adapters/rclone/rclone.go` :: `EnsureMegaHasherConfig`
  * `internal/adapters/rclone/rclone.go` :: `CheckVersion`

### Mega Concurrent Node Session Limits
NEVER spawn independent raw Mega upload threads outside Rclone's `rcd` pool.
* **Strict Rule:** **NEVER** bypass the supervised `rclone rcd` daemon for Mega transfers. Handle HTTP `509` per-IP limits with the circuit breaker, account cooldown, and backoff.
* **Why This Trap Exists (Plain English):** Mega invalidates concurrent node sessions and rate-limits per IP, producing node desync and session errors when multiple raw uploads race.
* **Protected Code Anchors:**
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.TransferFile`
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.CallRPC`
  * `internal/adapters/circuit.go` :: `CircuitBreaker`
  * `internal/adapters/circuit.go` :: `ComputeBackoff`

### Unauthenticated Loopback CSRF And Live SQLite Copy
NEVER expose `127.0.0.1:59432` without Bearer/`Origin`/`Host` checks, and NEVER copy a live `.sqlite` file without `VACUUM INTO`.
* **Strict Rule:** **NEVER** remove `Daemon.withGuard` (strict `Host`, `Origin` `403`, constant-time Bearer), and **NEVER** copy a live database directly. Use `db.SnapshotSQLiteFile` (`VACUUM INTO`) and confine `?app=` / relative paths with `security.ResolveConfinedPath`.
* **Why This Trap Exists (Plain English):** Loopback services are reachable by any local process and by DNS-rebinding pages, and copying a live WAL database can produce a torn snapshot.
* **Protected Code Anchors:**
  * `internal/server/server.go` :: `Daemon.withGuard`
  * `internal/security/security.go` :: `ValidateOrigin`
  * `internal/security/security.go` :: `ValidateLoopbackHost`
  * `internal/security/security.go` :: `ConstantTimeTokenMatch`
  * `internal/db/db.go` :: `SnapshotSQLiteFile`

### Orphaned Child Processes Without Job Object
NEVER spawn `rclone rcd`, `syncthing`, `adb`, or `kopia` on Windows without attaching them to a Windows Job Object.
* **Strict Rule:** **NEVER** launch adapters outside `security.JobSupervisor.AssignPID`. All children must use `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` and receive graceful shutdown RPCs on daemon exit.
* **Why This Trap Exists (Plain English):** Windows does not kill child processes when a parent exits normally, so a crashed or updated daemon would leave Rclone or Syncthing running and holding ports, locks, and credentials.
* **Protected Code Anchors:**
  * `internal/security/job_windows.go` :: `JobSupervisor`
  * `internal/security/job_windows.go` :: `JobSupervisor.AssignPID`
  * `internal/security/job_windows.go` :: `JobSupervisor.Close`

### ADB Windows CRLF Double Newline
NEVER parse `adb shell` stdout on Windows without stripping `\r`, and never confuse MediaStore `date_modified` (seconds) with `datetaken` (ms).
* **Strict Rule:** **NEVER** parse ADB output with string splitting that assumes `\n`. Execute ADB via Go argv arrays (`exec.Command`), query both `images/media` and `video/media` with `relative_path`, sanitize `\r\r\n`, and normalize timestamps to UTC seconds.
* **Why This Trap Exists (Plain English):** Windows ADB emits CRLF and sometimes doubled carriage returns, which corrupts key=value parsing and produces wrong media timestamps.
* **Protected Code Anchors:**
  * `internal/adapters/adb/adb.go` :: `SanitizeOutput`
  * `internal/adapters/adb/adb.go` :: `ParseMediaStoreOutput`
  * `internal/adapters/adb/adb.go` :: `Client.QueryMediaDelta`

### Google OAuth Testing Mode 7 Day Expiry
NEVER leave the Google Cloud OAuth consent screen in `Testing` mode for production personal use, or refresh tokens expire every 7 days.
* **Strict Rule:** **NEVER** ship with a `Testing`-mode OAuth client. Set the consent screen to `In Production`, request minimal scopes (`youtube.upload` + `youtube.force-ssl`), and seal tokens with Windows DPAPI.
* **Why This Trap Exists (Plain English):** Google deliberately expires refresh tokens after 7 days for unverified testing-mode apps, which silently breaks scheduled uploads.
* **Protected Code Anchors:**
  * `internal/security/dpapi_windows.go` :: `ProtectSecret`
  * `internal/config/config.go` :: `LoadOrInitSecrets`
  * `internal/config/config.go` :: `Paths`

### YouTube Daily Quota Burn
NEVER poll `videos.list` after uploads, and never restart failed uploads without the persisted resumable `Location` URI and PT quota ledger.
* **Strict Rule:** **NEVER** poll video status. Track the daily Pacific Time quota (`1,650` units/video, cap `9,600 / 10,000` via `Store.AddYouTubeQuota`) and persist resumable `Location` URIs before streaming chunks.
* **Why This Trap Exists (Plain English):** YouTube quota is a hard daily budget; a single polling loop or a restart from byte zero can burn the entire day's upload allowance.
* **Protected Code Anchors:**
  * `internal/adapters/youtube/uploader.go` :: `Uploader.ProcessJob`
  * `internal/db/db.go` :: `Store.AddYouTubeQuota`
  * `internal/db/db.go` :: `Store.GetYouTubeQuota`

### SQLite Multi Thread Busy Timeout
NEVER open SQLite without `WAL` + `PRAGMA busy_timeout = 5000`, and never flush per-chunk progress bars into SQLite on every tick.
* **Strict Rule:** **NEVER** remove the WAL and busy-timeout pragmas. Stream live metrics from memory (`<= 5 Hz` SSE), persist only discrete job state transitions, and guard schema changes with `PRAGMA user_version` + rolling `.bak` snapshots.
* **Why This Trap Exists (Plain English):** Concurrent UI reads, ingest writes, and per-tick progress updates contend for the same write lock; without WAL and a busy timeout the UI freezes with `database is locked`.
* **Protected Code Anchors:**
  * `internal/db/db.go` :: `Open`
  * `internal/telemetry/hub.go` :: `Hub.loop`
  * `internal/telemetry/hub.go` :: `Hub.Subscribe`
  * `internal/server/server.go` :: `Daemon.handleSSE`

### Windows Running Exe Lock During Upgrade
NEVER overwrite a running Windows `.exe` in place during an upgrade or uninstall.
* **Strict Rule:** **NEVER** write over a mapped executable. Stop the daemon via `POST /api/v1/shutdown` / `cloud-manager quit` before Inno Setup replacement, then perform the safe NTFS `.old` rename-swap and `--background` relaunch inside `cli.runUpgrade`.
* **Why This Trap Exists (Plain English):** Windows blocks writes to a running executable image even when no console window is visible, so an in-place upgrade fails or leaves a half-written binary.
* **Protected Code Anchors:**
  * `internal/cli/cli.go` :: `runUpgrade`
  * `internal/cli/cli.go` :: `runQuit`
  * `internal/server/server.go` :: `Daemon.handleShutdown`
