# Subsystem Deep Details (`subsystem-details.md`)
> Full code-anchor lists and the routing diagram for subsystems summarized in `docs/ARCHITECTURE.md`; each section links back to its canonical `[TYPE: Slug]` header.

## Security Boundaries — Deep Details
* **Code Anchors:**
  * `internal/security/security.go` :: `IsLoopbackBind`
  * `internal/security/security.go` :: `ValidateLoopbackHost`
  * `internal/security/security.go` :: `ValidateOrigin`
  * `internal/security/security.go` :: `ConstantTimeTokenMatch`
  * `internal/security/security.go` :: `SanitizeRelPath`
  * `internal/security/security.go` :: `ResolveConfinedPath`
  * `internal/security/security.go` :: `RedactSecrets`
  * `internal/security/security.go` :: `RedactMap`
  * `internal/security/security.go` :: `ValidateAppSlug`
  * `internal/security/security.go` :: `HasFreeSpaceHeadroom`
  * `internal/security/job_windows.go` :: `JobSupervisor`
  * `internal/security/dpapi_windows.go` :: `ProtectSecret`
  * `internal/server/server.go` :: `Daemon.withGuard`
  * `internal/config/config.go` :: `WriteAtomicNoBOM`
  * `internal/config/config.go` :: `Logger`

## Localhost App Backplane — Deep Details
* **Code Anchors:**
  * `internal/server/server.go` :: `Daemon`
  * `internal/server/server.go` :: `Daemon.handleAppBackplaneSync`
  * `internal/server/server.go` :: `Daemon.handleMCP`
  * `internal/server/server.go` :: `Daemon.handleShutdown`
  * `internal/server/server.go` :: `Daemon.handleAccounts`
  * `internal/server/runner.go` :: `RunForegroundDaemon`
  * `internal/server/runner.go` :: `ProbeRunningDaemon`
  * `internal/cli/cli.go` :: `Run`
  * `internal/cli/cli.go` :: `runOpenURI`
  * `internal/cli/cli.go` :: `runQuit`
  * `internal/cli/cli.go` :: `runUpgrade`
  * `internal/cli/cli.go` :: `runIcon`
  * `internal/branding/logo.go` :: `PNG`
  * `internal/branding/logo.go` :: `ICO`
  * `internal/tray/tray_windows.go` :: `loadTrayIcons`
  * `internal/adapters/kopia/bridge.go` :: `Bridge.CreateSnapshot`
  * `internal/db/db.go` :: `SnapshotSQLiteFile`
  * `internal/db/db.go` :: `Store.DeleteAccount`
  * `internal/db/db.go` :: `Store.SoftDeleteFile`
  * `internal/db/db.go` :: `Store.ResolveTombstone`

## Rclone Pool & Catalog Reconciliation — Deep Details
* **Code Anchors:**
  * `internal/adapters/rclone/rclone.go` :: `Supervisor`
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.Start`
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.RefreshQuota`
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.ReconcileRemote`
  * `internal/adapters/rclone/rclone.go` :: `Supervisor.TransferFile`
  * `internal/adapters/rclone/rclone.go` :: `ValidateSyncMode`
  * `internal/adapters/rclone/rclone.go` :: `EnsureMegaHasherConfig`
  * `internal/adapters/circuit.go` :: `CircuitBreaker`
  * `internal/db/db.go` :: `Store.SetRemoteCursor`
  * `internal/db/db.go` :: `Store.AddTombstone`
  * `internal/db/db.go` :: `Store.ListDuplicates`
  * `internal/db/db.go` :: `Store.SearchCatalog`

## Virtualized Explorer & Material 3 UI — Deep Details
* **Code Anchors:**
  * `web/src/main.ts` :: `bootstrapApp`
  * `web/src/main.ts` :: `openCommandPalette`
  * `web/src/main.ts` :: `switchView`
  * `web/src/views/explorer.ts` :: `renderExplorerView`
  * `web/src/views/explorer.ts` :: `renderProgressCard`
  * `web/src/views/backplane.ts` :: `renderBackplaneView`
  * `web/src/views/phone.ts` :: `renderPhoneView`
  * `web/src/views/settings.ts` :: `renderSettingsView`
  * `web/src/views/youtube.ts` :: `renderYouTubeView`
  * `web/src/theme.ts` :: `applyTheme`
  * `web/src/theme.ts` :: `applyDensity`
  * `web/src/icons.ts` :: `brandLogoEl`
  * `web/src/ui.ts` :: `openModalDialog`
  * `web/src/ui.ts` :: `showToast`
  * `web/src/ui.ts` :: `showQuickLookModal`
  * `internal/server/server.go` :: `Daemon.serveIndexWithSession`
  * `internal/telemetry/hub.go` :: `Hub.loop`

## Smart Routing — Diagram & Deep Details
* **Plain-English Walkthrough:** Rules are evaluated in ascending priority order; the first match wins. If the chosen account lacks usable quota, the tracker spills to the next account while preserving the 500 MiB safety floor, then queues the transfer.

```mermaid
flowchart LR
    classDef inNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef ruleNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef spillNode fill:#b45309,stroke:#78350f,color:#ffffff
    classDef outNode fill:#15803d,stroke:#14532d,color:#ffffff

    FILE(["Incoming File"]):::inNode -->|submit| RULES["Load Enabled Rules (priority ASC)"]:::ruleNode
    RULES -->|evaluate in order| MATCH{"First Match?"}:::ruleNode
    MATCH -->|yes| QUOTA{"Target Has Quota?"}:::ruleNode
    QUOTA -->|yes| DISPATCH(["Queue Rclone / YouTube Job"]):::outNode
    QUOTA -->|no| SPILL["Spill to Next Account (500 MiB floor)"]:::spillNode
    SPILL -->|retry target| DISPATCH
    MATCH -->|no| FALLBACK["Fallback Account"]:::spillNode
    FALLBACK -->|last resort| DISPATCH

    subgraph Legend["Legend (Color Guide)"]
        LI["Blue = Incoming File"]:::inNode
        LR["Teal = Rule Evaluation"]:::ruleNode
        LS["Amber = Spillover / Fallback"]:::spillNode
        LO["Green = Queued Job"]:::outNode
    end
```

* **Code Anchors:**
  * `internal/routing/router.go` :: `Evaluate`
  * `internal/routing/router.go` :: `matchesRule`
  * `internal/routing/router.go` :: `QuotaReservationTracker`
  * `internal/routing/router.go` :: `SafetyFloorBytes`
  * `internal/routing/router.go` :: `BandwidthCapKBps`
  * `internal/server/server.go` :: `Daemon.handleRuleSimulate`
  * `web/src/views/rules.ts` :: `renderRulesView`
