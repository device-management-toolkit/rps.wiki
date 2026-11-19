# RPS Provisioning Improvements

**Issue:** [#2935](https://github.com/device-management-toolkit/rps/issues/2935)

These changes improve activation and reconfiguration performance, authentication recovery, and provisioning diagnostics.

**Repos changed:**

| Repo | PR | Purpose |
| --- | --- | --- |
| `rps` | [#3039](https://github.com/device-management-toolkit/rps/pull/3039) | Supports streamed TLS records and session-scoped tunnel recovery |
| `rps` | [#3008](https://github.com/device-management-toolkit/rps/pull/3008) | Reuses verified TLS identities and avoids repeated provisioning work |
| `rps` | [#3040](https://github.com/device-management-toolkit/rps/pull/3040) | Recovers from authentication challenges with bounded retries |
| `rps` | [#3041](https://github.com/device-management-toolkit/rps/pull/3041) | Adds provisioning state and tunnel diagnostics |
| `rpc-go` | [#1676](https://github.com/device-management-toolkit/rpc-go/pull/1676) | Streams TLS bytes immediately when RPS supports it, retaining buffered compatibility |

## Highlights

### Faster TLS communication

- RPC-go previously waited for one second of silence before forwarding buffered TLS data to RPS. This delay could repeat throughout activation and reconfiguration, adding time even when AMT responded quickly.

- RPC-go now forwards TLS bytes as they arrive when RPS advertises streaming support through a tunnel session ID. RPS handles records split across messages and preserves encrypted handshake data. Older RPS versions continue to use buffered forwarding, so updated RPC-go remains compatible with deployments that do not support streaming.

### Less repeated provisioning work

- The provisioning flow could repeat AMT inventory reads, Vault reads, certificate validation, and completed TLS setup across activation phases. These operations added time even when the required information had already been retrieved or the setup had already completed.

- RPS now shares certificate validation results within a validation pass. It reads the device identity from `devices/<uuid>` and the expected MPS root/key from `MPSCerts` in Vault, then shares the selected certificate and validation inputs. Recent AMT inventory can also be reused while the same tunnel session remains stable. Session changes and reset or reconfiguration signals prevent stale inventory from being reused.

- Activation phase re-entry avoids repeating completed TLS setup. Expected cleanup HTTP responses, such as a 400 when an object is absent, can preserve a working tunnel and continue provisioning rather than reconnecting unnecessarily. Transport failures still reset the tunnel and follow recovery.

### Reuse of a verified TLS identity

- Reconfiguration could replace an existing usable TLS certificate and key, then wait for TLS rollover. RPS now retains that identity only when the device state, requested profile, and certificate checks justify reuse.

- The active certificate must match the identity stored in Vault, be signed by the expected MPS root, match the device hostname, and have a valid credential association. The certificate and root must be valid with more than 30 days remaining. The control mode and TLS settings must match the reuse policy. Mutual TLS, supplied certificates, unsupported signing authorities, IEEE 802.1X, and Wi-Fi profiles use the existing provisioning path.

- A final live check confirms that the approved identity remains valid after cleanup and configuration. Failed or mismatched checks clear the retained identity and fall back to normal TLS provisioning. Retained identities require peer verification even when `amt_post_tls_reject=false`.

- When the unchanged identity and current session justify it, RPS skips the TLS rollover wait. The old tunnel is still closed and a fresh authenticated tunnel is established. The configured wait remains where reuse cannot justify skipping it, including applicable legacy port-switch flows.

- CIRA policies and the MPS entry are still removed and recreated. TLS reuse preserves an eligible device TLS certificate and key; it does not skip the rest of reconfiguration.

### Stronger tunnel recovery

- Delayed data, closure notifications, or errors from an old tunnel could interfere with a replacement connection. Streaming events now carry connection/session ownership so obsolete events can be ignored without disturbing the current tunnel.

- Final response bytes are delivered before closure is processed. RPS can determine whether the HTTP response completed and recover when it was interrupted. RPC-go also reports TLS write failures without terminating the executor, and queued requests belonging to a closed session cannot write old encrypted data into a fresh connection.

### Authentication recovery

- Recoverable 401 authentication challenges during `AdminSetup`, `UpgradeClientToAdmin`, `ChangeAMTPassword`, and `SetMEBxPassword` could enter failure handling instead of retrying the affected operation.

- RPS now passes the response through the existing authentication error handling, updates the digest challenge, and retries the original step within the existing retry limit. The retry counter resets after success. Persistent authentication failures still follow failure handling. Status checks remain for uncertain commit timeouts because an operation may have succeeded before the timeout.

- This improves provisioning reliability. No measurable time reduction was observed in the normal activation and reconfiguration flows tested.

### Better provisioning diagnostics

- Debug logs expose provisioning state changes, including the client, actor, state, status, and triggering event. Repeated identical snapshots are suppressed. Tunnel connection logs include the port, session ID, and certificate-verification setting, helping correlate state transitions with reconnects.

- These changes improve troubleshooting visibility without changing provisioning transitions or recovery decisions.

## Testing observations

### AMT 21 optimization comparison

- The same AMT 21 device, profile, and settings were used for each configuration. Each received one fresh activation followed by one reconfiguration, without `--tls-tunnel`.

| RPS build | RPC-go build | Activation | Reconfiguration | Reduction vs baseline: activation / reconfiguration |
| --- | --- | ---: | ---: | ---: |
| Main | Existing `2.x.x` | 194.39 s | 105.68 s | — |
| Streaming | Streaming | 91.13 s | 28.17 s | 53.12% / 73.34% |
| Streaming + TLS reuse | Streaming | 73.19 s | 6.21 s | 62.35% / 94.12% |

- **Overall, the optimization changes together reduce activation time by 62.35% and reconfiguration time by 94.12% compared with baseline on AMT 21.**

- Streaming reduced activation by **103.26 seconds** and reconfiguration by **77.51 seconds**. Adding TLS reuse and the associated provisioning optimizations reduced those times by a further **17.94 seconds** and **21.96 seconds**, respectively.

- With authentication recovery included, normal activation took **73.03 seconds** and reconfiguration took **6.13 seconds**. The small difference from 73.19/6.21 seconds is treated as run variation, rather than an additional optimization.

- Durations are measured from RPS receiving the activation request to final provisioning status, excluding RPC startup. These are single-run comparisons, and percentages are cumulative reductions against baseline. The isolated streaming configuration includes both RPS streaming support and RPC-go streaming; its reduction is not attributed to either component alone. Diagnostics was not included in this comparison.

### Testing on other AMT versions

- These changes were also tested on several other AMT versions. The activation and reconfiguration times are as follows:

| AMT version | Activation | Reconfiguration |
| --- | ---: | ---: |
| 12 | 36.71 s | 17.77 s |
| 15 | 41.22 s | 18.85 s |
| 16 | 39.29 s | 19.31 s |

- These results cover streaming and TLS reuse together. They are single-run RPS durations, excluding RPC startup, and should not be treated as measurements of each individual change. AMT 16 reconfiguration included the 15-second port-switch wait.

- Activation and reconfiguration were also tested on **AMT versions 12, 15, and 16**.

### Compatibility and regression coverage

- Comparisons using the same RPS main build with existing and updated RPC-go completed on AMT 21 and AMT 16 with essentially unchanged timings. Immediate streaming gains require RPS streaming support; older RPS retains buffered forwarding.

- Automated regression tests cover fragmented TLS records, stale sessions, response completion and interruption, read/write failures, certificate eligibility, shared validation inputs, and bounded authentication retries.

## PR / Issue Links

- Parent issue: [rps#2935](https://github.com/device-management-toolkit/rps/issues/2935).
- RPS: [#3039](https://github.com/device-management-toolkit/rps/pull/3039), [#3008](https://github.com/device-management-toolkit/rps/pull/3008), [#3040](https://github.com/device-management-toolkit/rps/pull/3040), [#3041](https://github.com/device-management-toolkit/rps/pull/3041).
- RPC-go: [#1676](https://github.com/device-management-toolkit/rpc-go/pull/1676).
