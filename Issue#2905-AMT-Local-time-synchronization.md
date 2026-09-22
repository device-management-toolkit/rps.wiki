# AMT Local Time Synchronization Support

## Summary

Adds support for synchronizing AMT's clock using `AMT_TimeSynchronizationService.EnableLocalTimeSync` (via LMS) as a faster, single-call alternative to the legacy two-call flow (`GetLowAccuracyTimeSynch` + `SetHighAccuracyTimeSynch`), while preserving full backward compatibility when LMS is unavailable.

**Parent issue:** `device-management-toolkit/rps#2905`
**Sub issue:** `device-management-toolkit/rpc#1561`

**Repos changed:**

| Repo | PR | Purpose |
|---|---|---|
| `wsman-messages` | #1397 | Adds `EnableLocalTimeSync` WSMAN builder |
| `rpc-go` | #1560 | Detects LMS availability, reports `lmsAvailable` to RPS |
| `rpc-go` | #1562 | Adds remote RPS support to `configure sync-clock` CLI |
| `rps` | #2912 | Branches sync-time state machine on `lmsAvailable`; adds digest-retry fix |

---

## Problem Statement

The legacy time-sync flow requires two round-trip WSMAN calls and doesn't leverage the newer, simpler `EnableLocalTimeSync` method available on AMT firmware supporting LMS. There was also no way to trigger remote (RPS-driven) time sync from the CLI — `configure sync-clock` only ran locally.

---

## High-Level Flow

```mermaid
flowchart TD
    A[rpc-go: activate / configure sync-clock] --> B{LMS reachable on 16992/16993?}
    B -- yes --> C[lmsAvailable = true]
    B -- no, fallback to LME --> D[lmsAvailable = false]
    C --> E[Send initial payload to RPS<br/>lmsAvailable=true]
    D --> F[Send initial payload to RPS<br/>lmsAvailable=false]
    E --> G[RPS Maintenance/SyncTime state machine]
    F --> G
    G -- lmsAvailable=true --> H[EnableLocalTimeSync]
    G -- lmsAvailable=false --> I[GetLowAccuracyTimeSynch -> SetHighAccuracyTimeSynch]
    H --> J[AMT WSMAN response]
    I --> J
    J -- 401 Digest challenge --> K[Parse WWW-Authenticate,<br/>retry with Authorization]
    K --> J
    J -- 200 success --> L[synctime completed successfully]
```

### CLI routing (rpc-go #1562)

```mermaid
flowchart LR
    A[rpc configure sync-clock] --> B{--url provided?}
    B -- no --> C[Local legacy flow<br/>GetLowAccuracyTimeSynch/SetHighAccuracyTimeSynch]
    B -- yes --> D[Build rps.Request<br/>Command=maintenance, SubCommand=syncclock]
    D --> E[rps.ExecuteCommand]
    E --> F[NewExecutor probes LMS,<br/>falls back to LME if unreachable]
    F --> G[PrepareInitialMessage<br/>lmsAvailable = executor result]
    G --> H[WebSocket connect to RPS]
```

### RPS digest-auth retry (fix in #2912)

```mermaid
sequenceDiagram
    participant RPC as rpc-go (relay)
    participant AMT as AMT firmware
    participant RPS as RPS SyncTime machine
    RPS->>RPC: EnableLocalTimeSync request (no Authorization)
    RPC->>AMT: forward request
    AMT-->>RPC: 401 + WWW-Authenticate
    RPC-->>RPS: forward 401 response
    RPS->>RPS: ERROR state parses digest challenge
    RPS->>RPC: retry EnableLocalTimeSync (with Authorization)
    RPC->>AMT: forward retried request
    AMT-->>RPC: 200 ReturnValue=0
    RPC-->>RPS: forward success
    RPS->>RPS: SUCCESS -> DONE
```

---

## Implementation Details

### 1. `wsman-messages` (PR #1397)

- `src/amt/actions.ts`: added `ENABLE_LOCAL_TIME_SYNC` action URI.
- `src/amt/methods.ts`: added `ENABLE_LOCAL_TIME_SYNC` method name.
- `src/amt/messages.ts`: `TimeSynchronizationService.EnableLocalTimeSync(enable: boolean)` builds the WSMAN XML including the required `<h:Enable>` body parameter (root cause of an earlier `SchemaValidationError` — the parameter was initially missing).
- Verified against real AMT firmware (16.1.35, 18.1.18, 20.0.5): `ReturnValue: 0`, confirmed via `Get()` showing `LocalTimeSyncEnabled` toggling.

### 2. `rpc-go` — LMS availability detection (PR #1560)

- `internal/rps/executor.go`: `NewExecutor()` sets `lmsAvailable = true` when the LMS TCP probe succeeds; falls back to LME and sets `lmsAvailable = false` on dial failure.
  - Test seam: package-level `newLMSConnection`/`newLMEConnection` function variables allow injecting fakes to deterministically test both branches without real hardware.
- `internal/rps/message.go`: `MessagePayload.LMSAvailable bool` (no `omitempty`, always serialized) added alongside the pre-existing `LMSInstalled` field.
  - **`LMSInstalled`** (older field): whether LMS is installed/detected — used for console/device info.
  - **`LMSAvailable`** (new field): whether LMS was actually usable for *this* activation — consumed by RPS to pick the sync method.
- `internal/rps/rps.go`: `ExecuteCommand` reorders so `NewExecutor()` runs before `PrepareInitialMessage()`, ensuring the LMS/LME probe completes before the payload (which reports `lmsAvailable`) is built.
- Permanent debug log: `sending lmsAvailable=<bool> in initial payload to RPS`.

### 3. `rpc-go` — remote `configure sync-clock` CLI (PR #1562)

- `internal/commands/configure/syncclock.go`:
  - Added `-u/--url` flag.
  - `Run()`: if `URL` is set, ensures AMT password then calls `rps.ExecuteCommand` (via `executeRemoteSyncClock` seam for testability) with `Command=maintenance`, `SubCommand=syncclock`.
  - If `URL` is empty, behavior is unchanged (local legacy flow).
- `config.yaml` / `README.md`: documented the new `url` flag and remote invocation example.
- Tests: request-construction test, remote-success test, remote-RPS-error test — all via the `executeRemoteSyncClock` function-variable seam (no live RPS/network needed).

### 4. `rps` (PR #2912)

- `src/models/RCS.Config.ts`: `Payload.lmsAvailable?: boolean`.
- `src/DataProcessor.ts`: `buildMaintenanceEvent` case `'synctime'` passes through `lmsAvailable: payload.lmsAvailable === true`.
- `src/stateMachines/maintenance/syncTime.ts`:
  - `INITIAL.SYNC_TIME` is now a guarded array: `lmsAvailable === true` → `ENABLE_LOCAL_TIME_SYNC`; else → legacy `GET_LOW_ACCURACY_TIME_SYNCH`.
  - **Digest retry fix:** `ENABLE_LOCAL_TIME_SYNC.onError` now routes through the shared `ERROR` state machine (same digest-challenge/retry logic used by the legacy path) instead of going straight to `FAILED`. `NEXT_STATE` gained a guard (`isEnableLocalTimeSync`) to return to `ENABLE_LOCAL_TIME_SYNC` after a successful auth retry.
- Tests added: success, digest-retry-then-success, and AMT-level `ReturnValue` failure for `EnableLocalTimeSync`.

---

## Validation Evidence

**End-to-end, live AMT device, LMS available:**
```text
sending lmsAvailable=true in initial payload to RPS
Status: synctime completed successfully
```
RPS log: `INITIAL -> SYNC_TIME`, `WSMAN RESPONSE: HTTP 401` (expected digest challenge) → retry → `synctime completed succesfully` → `DONE`.

**LMS unavailable (LME fallback), both local and remote CLI paths:**
```text
LMS dial failed (...); falling back to LME (in-band HECI/APF)
sending lmsAvailable=false in initial payload to RPS
```
Confirmed legacy `GetLowAccuracyTimeSynch`/`SetHighAccuracyTimeSynch` flow runs in both cases.

**Local `configure sync-clock` (no `--url`):** unaffected in either LMS state — always legacy flow, confirming no regression.

---

## One-liners

- **LMS available:** Remote RPS uses `EnableLocalTimeSync`; local sync uses the legacy `GetLowAccuracyTimeSynch`/`SetHighAccuracyTimeSynch` flow.
- **LMS unavailable:** Both remote RPS and local sync fall back to the legacy `GetLowAccuracyTimeSynch`/`SetHighAccuracyTimeSynch` flow via LME.

---

## Known Gaps / Follow-ups

1. **CI dependency ordering:** `rps` PR #2912 requires `wsman-messages` #1397 to be merged and published first (bump `rps/package.json` version, remove local `npm link`) — CI compile fails against the currently published `wsman-messages` package until then.
2. **Separate follow-up issue** (rpc-go, tracked against #2905): no `configure sync-clock` remote support existed before #1562; that gap is now closed by this stacked PR.
3. Exact synchronized time value is not currently logged by RPS (only success/failure and the `401`/retry sequence are visible in logs) — could be added as a deliberate, sanitized debug log if needed later.

---

## PR / Issue Links

- Parent issue: `device-management-toolkit/rps#2905`
- `wsman-messages#1397`
- `rpc-go#1560` (LMS availability detection)
- `rpc-go#1561` (issue: remote sync-clock CLI gap)
- `rpc-go#1562` (remote sync-clock CLI implementation)
- `rps#2912` (sync-time branching + digest retry fix)
