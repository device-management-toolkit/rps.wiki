# Structured Provisioning Failure Diagnostics

## Summary

When provisioning fails, RPS now tells `rpc-go` what went wrong: an error code, a short reason, which WSMAN call failed, and which state-machine step it failed in. The user can find the cause from the `rpc-go` output, without access to RPS server logs.

**Parent issue:** `device-management-toolkit/rps#2999`

**Repos changed:**

| Repo | PR | Purpose |
|---|---|---|
| `rps` | #3028 | Error catalog: the list of error codes and their descriptions |
| `rps` | #3029 | Shared helpers the state machines use to record a failure |
| `rps` | #3030 | Activation and deactivation send the failure details |
| `rps` | #3031 | Network, TLS, CIRA, AMT features and unconfiguration results carry the full failure details |
| `rps` | #3032 | Maintenance and time sync send the failure details |
| `rps` | #3038 | AMT return values are reported with a named code and reason |
| `rps` | #3043 | Bumps `wsman-messages` to 6.4.0, which #3038 needs |
| `rpc-go` | #1716 | Shows the failure details and returns a matching exit code |
| `wsman-messages` | #1468 | Names and descriptions for AMT return values (released in 6.4.0, used by `rps` #3038) |

The `rps` PRs #3028 to #3032 and #3038 are stacked; merge them in order.

---

## Problem Statement

Before this change, a failure reached `rpc-go` as a plain text line such as `Failed to add wireless profile`. The code returned by AMT was dropped, and the real cause (a timeout, a rejected request, a service error) stayed in the RPS logs. A user without those logs could not tell which call failed or why.

---

## High-Level Flow

```mermaid
flowchart TD
    A[State machine step sends a WSMAN call] --> B{Did it work?}
    B -- yes --> C[Go to the next step]
    B -- no --> D[Record the failure:<br/>step, WSMAN call, AMT return value or error]
    D --> E[Look up the error catalog<br/>to get a code and a reason]
    E --> F{Does this failure stop the flow?}
    F -- yes: activation, deactivation, maintenance --> G[Send 'error' message<br/>with an Error block]
    F -- no: network, TLS, CIRA,<br/>AMT features, unconfiguration --> H[Carry on, then send 'success' message<br/>with the details on the failed component]
    G --> I[rpc-go prints code, reason, call and step<br/>and exits with a failure code]
    H --> I
    E -. also, on the server side .-> J["RPS writes one log line and one MQTT event<br/>for each failure"]
    J --> K["WSMAN error (from AMT)<br/>codes starting with WSMAN_ or AMT_<br/><br/>Log and MQTT carry what rpc-go receives:<br/>code, reason, WSMAN call, step,<br/>AMT return value or HTTP status, error text"]
    J --> L["RPS error (database, secrets, MPS, EA)<br/>codes starting with RPS_<br/><br/>rpc-go and MQTT get the code, reason and step.<br/>The internal error text and HTTP status<br/>are written to the RPS log only"]
```

---

## What RPS Sends

All new fields are optional. The old fields are unchanged.

**When the whole flow fails**, the message has an `Error` block:

```json
"Error": {
  "Code": "WSMAN_TIMEOUT",
  "Component": "Activation",
  "Step": "COMMIT_CHANGES",
  "Reason": "Timed out waiting for a WSMAN response from AMT",
  "WsmanCall": "AMT_SetupAndConfigurationService.CommitChanges"
}
```

**When only one part fails** (for example a Wi-Fi profile), the flow continues and the details are on that component. A failed component carries the same failure fields as the `Error` block:

```json
"WirelessNetwork": {
  "Result": "Failure",
  "Details": "Failed to add corp-wifi",
  "Code": "AMT_WIFI_NOT_SUPPORTED",
  "Step": "ADD_WIFI_SETTINGS",
  "Reason": "Wireless settings are not supported by this device",
  "WsmanCall": "AMT_WiFiPortConfigurationService.AddWiFiSettings",
  "AmtReturnValue": 1
}
```

The components are `Activation`, `WiredNetwork`, `WirelessNetwork`, `TLS`, `CIRAProxy` and `CIRAConnection`. Three more are sent only when that step failed: `Network` (the shared network setup that runs before RPS knows which interfaces the device has), `Features` (AMT features) and `Unconfiguration` (removing the old configuration).

### Error code families

| Code starts with | Where the failure came from | Example |
|---|---|---|
| `AMT_`, `IPS_RV_`, `CIM_RV_` | AMT answered with a non-zero return value that the `wsman-messages` table for that method lists; the number is also in `AmtReturnValue` | `AMT_WIFI_NOT_SUPPORTED` (1) |
| `AMT_METHOD_FAILED` | AMT answered with a non-zero return value the table does not list; the number is in `AmtReturnValue` | `AMT_METHOD_FAILED` (2066) |
| `WSMAN_` | The call did not complete: timeout, TLS tunnel, bad response, HTTP error | `WSMAN_TIMEOUT` |
| `RPS_DB_`, `RPS_SECRETS_`, `RPS_MPS_`, `RPS_EA_` | A service that RPS depends on failed | `RPS_DB_PROFILE_NOT_FOUND` |
| `RPS_CERT_`, `RPS_TLS_`, `RPS_CONFIG_` | Certificate, tunnel, or profile/domain problem | `RPS_CONFIG_INVALID_PROFILE` |

---

## One-liners

- **Error catalog:** all codes and descriptions live in one file, `src/utils/errorCatalog.ts`. Adding a code is one new row; no state machine changes.
- **AMT return values:** never dropped. The raw number is always sent in `AmtReturnValue` with the WSMAN call that returned it. When the `wsman-messages` table for that method lists the value, the code and reason name it (for example `IPS_RV_AUTHENTICATION_FAILED`). When it does not, the step's own code is kept (for example `RPS_ACTIVATION_FAILED`), or `AMT_METHOD_FAILED` if the step has none. RPS keeps no copy of the tables.
- **Sensitive detail:** for `RPS_*` codes the underlying error text and HTTP status stay in the RPS log. The text can name internal hosts and paths, and the status came from an internal service, not from AMT.
- **Logs match the client:** RPS writes one log line and one MQTT event for the failure that ends a flow and for each failed component, with the same details that `rpc-go` receives.
- **rpc-go exit codes:** `rpc-go` returns its existing exit codes, chosen from the failed component: 102 activation, 103 network or wired network, 104 CIRA, 105 TLS, 106 Wi-Fi, 107 AMT features, 114 unconfiguration. No new codes are added.
- **Behaviour change in rpc-go:** an activation that succeeds but has a failed network, TLS, CIRA, AMT features or unconfiguration step now exits with that step's code instead of 0.
- **Errors always fail the run:** when RPS sends an `error` message, `rpc-go` exits non-zero even if the message has no `Error` block (an older RPS, or a failure raised before the state machine starts).
- **Backward compatible:** older `rpc-go` ignores the new fields; newer `rpc-go` works with an older RPS that does not send them. The REST API is not changed.

---

## Known Gaps / Follow-ups

1. Failures that happen before the state machine starts (missing profile, wrong AMT password, DNS suffix mismatch) do not have a structured code yet.
