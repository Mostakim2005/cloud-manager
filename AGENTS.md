# Project Operating Instructions (`AGENTS.md`)
> Inherits universal operating rules, tool routing, security boundaries, and delivery workflow from global `AGENTS.md`. Do not duplicate those rules here.

## 1. Run & Recover
- **Run GUI / tray:** `CloudManager.exe` (or `go run ./cmd/cloud-managerd`)
- **CLI health check:** `cloud-manager health --json`
- **Backend tests:** `go test -race ./cmd/... ./internal/...`
- **Frontend tests:** `cd web && npm test`
- **Smoke check:** `python scripts/validate-repo.py` and `go test ./cmd/... ./internal/...`.

## 2. Repository Identity & Stack
- **Project Name:** Cloud Manager (`cloud-manager`)
- **Verification Mode:** `GitHub-First (Remote Configured)` — `https://github.com/Mostakim2005/cloud-manager`, PolyForm Noncommercial License 1.0.0. Status: Implemented (Phases 1–4 + per-user Windows installer).
- **Runtime / Stack:** Go 1.24 (`CGO_ENABLED=0`), TypeScript 5.7 on Node.js 22; native Go loopback daemon (`127.0.0.1:59432`) + TypeScript/Vite Material 3 Tonal UI + Win32 System Tray. External adapters (`Rclone >= v1.66`, `Syncthing`, `Kopia`, optional `ADB`, `SQLite 3`) run supervised via Windows Job Objects; pure-Go `modernc.org/sqlite` provides SQLite WAL + FTS5 + `VACUUM INTO`.
- **Target OS / Build Output:** Windows 10/11 x64 — `CloudManager-Setup.exe` (Inno Setup) + portable `CloudManager.exe` (`-H=windowsgui`), `cloud-manager.exe`, `cloud-managerd.exe`.
- **Shared Libraries & Local Ports:** `127.0.0.1:59432` (HTTP + `<= 5 Hz` SSE + `/mcp`), opt-in Browser QR Drop-Zone `:53317` (OFF by default), ephemeral `127.0.0.1:0` for `rclone rcd` & Syncthing, and `RAG Manager :27130`. Secrets in `%USERPROFILE%\.local\share\ecosystem-secrets.json`; registry in `%LOCALAPPDATA%\SharedLibraries\ecosystem-registry.json`; Material 3 CSS tokens in `%LOCALAPPDATA%\SharedLibraries\m3-tokens\m3-tokens.css`.

## 3. Verification & Build Commands
- **Format & Lint:** `gofmt -l cmd internal` and `cd web && npm run lint`
- **Static Type Check:** `cd web && npx tsc --noEmit`
- **Backend Tests:** `go test -race ./cmd/... ./internal/...`
- **Frontend Tests:** `cd web && npm test`
- **Security Scan:** `cd web && npm audit --audit-level=high`
- **Build & Smoke Test:** `cd web && npm run build`, then `CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w"` for all three entrypoints; CLI smoke: `health --json`, `route test`, `upgrade --dry-run`, `icon`.
- **Installer:** `ISCC.exe packaging\CloudManager.iss` -> `CloudManager-Setup.exe`.
- **Structure & Doc Parity:** `python scripts/validate-repo.py`.

## 4. Repository Layout
- `.github/workflows/` — `ci.yml` (Ubuntu + Windows verification) and tag-triggered `release.yml`.
- `cmd/` — `CloudManager/` (tray + dashboard launcher), `cloud-manager/` (CLI), `cloud-managerd/` (daemon).
- `internal/` — `branding/`, `security/`, `config/`, `db/`, `telemetry/`, `routing/`, `ingest/`, `adapters/{rclone,syncthing,adb,lanqr,youtube,kopia}/`, `qrsvg/`, `doctor/`, `tray/`, `webui/`, `server/`, `cli/`.
- `web/` — TypeScript + Vite Material 3 UI (`src/`, `public/favicon.svg`, `tests/`, `vite.config.ts`).
- `packaging/` — `CloudManager.iss` (Inno Setup).
- `scripts/` — `validate-repo.py`, `report-ci-failure.py`.
- `docs/` — Plain Markdown documentation (`PRODUCT.md`, `ARCHITECTURE.md`, `DECISIONS_AND_TRAPS.md`, `modules/implementation-plan.md`, `modules/subsystem-details.md`).
- `preview/` — On-demand HTML visual previews (HTML never inside `docs/`).

## 5. Critical Trap Warnings
*(Full rationale and code anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
- **Mega Missing ModTime & Remote Hash:** Never run timestamp `bisync` on Mega; use Rclone `hasher` Append/Archive.
- **Mega Concurrent Node Session Limits:** Never bypass `rclone rcd` with parallel raw Mega uploads; handle HTTP `509` with circuit breaker + cooldown.
- **Unauthenticated Loopback CSRF & Live SQLite Copy:** Never expose `:59432` without Bearer/`Origin`/`Host` checks, and never copy live `.sqlite` without `VACUUM INTO`.
- **Orphaned Child Processes Without Job Object:** Always attach `rclone rcd`, `syncthing`, `adb`, and `kopia` children to a Windows Job Object.
- **ADB Windows CRLF Double Newline:** Always strip `\r`, query `images/media` + `video/media`, and normalize MediaStore timestamps to UTC seconds.
- **Google OAuth Testing Mode 7-Day Expiry:** Keep the Google OAuth consent screen `In Production`.
- **YouTube Daily Quota Burn:** Never poll `videos.list`; track the `9,600 / 10,000` PT quota ledger and persist resumable `Location` URIs.
- **SQLite Multi-Thread Busy Timeout:** Always open SQLite with `WAL` + `PRAGMA busy_timeout = 5000`; keep live progress in memory.
- **Windows Running Exe Lock During Upgrade:** Always stop the daemon via `cloud-manager quit` before Inno Setup replacement or `.old` rename-swap.
