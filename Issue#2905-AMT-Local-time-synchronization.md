# AMT Local Time Synchronization Support

## Summary

Adds support for synchronizing AMT's clock using `AMT_TimeSynchronizationService.EnableLocalTimeSync` (via LMS) as a faster, single-call alternative to the legacy two-call flow (`GetLowAccuracyTimeSynch` + `SetHighAccuracyTimeSynch`), while preserving full backward compatibility when LMS is unavailable.

**Parent issue:** `device-management-toolkit/rps#2905`
**Sub issue:** `device-management-toolkit/rpc#1561`

**Repos changed:**

| Repo | PR | Purpose |
|---|---|---|
| `wsman-messages` | #1397 | Adds `EnableLocalTimeSync` WSMAN builder |
| `rpc-go` | #1560 | This PR is closed, no longer needed(Detects LMS availability, reports `lmsAvailable` to RPS) |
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

## One-liners

- **LMS available:** Remote RPS uses `EnableLocalTimeSync`; local sync uses the legacy `GetLowAccuracyTimeSynch`/`SetHighAccuracyTimeSynch` flow.
- **LMS unavailable:** Both remote RPS and local sync fall back to the legacy `GetLowAccuracyTimeSynch`/`SetHighAccuracyTimeSynch` flow via LME.

- External payload field (from rpc): `lmsInstalled`
- Internal RPS event/state field: `lmsAvailable`
- `lmsInstalled === true`: use `EnableLocalTimeSync`
- `lmsInstalled === false` or omitted: use legacy synchronization flow

---

## Known Gaps / Follow-ups

1. **Separate follow-up issue** (rpc-go, tracked against #2905): no `configure sync-clock` remote support existed before #1562; that gap is now closed by this stacked PR.
2. Exact synchronized time value is not currently logged by RPS (only success/failure and the `401`/retry sequence are visible in logs) — could be added as a deliberate, sanitized debug log if needed later.

---

## PR / Issue Links

- Parent issue: `device-management-toolkit/rps#2905`
- `wsman-messages#1397`
- `rpc-go#1560` (LMS availability detection) -- not needed, PR closed
- `rpc-go#1561` (issue: remote sync-clock CLI gap)
- `rpc-go#1562` (remote sync-clock CLI implementation)
- `rps#2922`
- `rps#2912` (sync-time branching + digest retry fix)
