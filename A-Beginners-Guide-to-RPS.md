# A Beginner's Guide to RPS

This guide follows how RPS (Remote Provisioning Server) activates and configures Intel Active Management Technology (AMT), the management firmware on a device. RPC-Go relays communication between RPS and AMT, while MPS (Management Presence Server) supports ongoing management after activation.

> **Scope:** Stages 1–8 follow one first-time activation of AMT into Admin Control Mode (ACM). This example starts with non-TLS WS-Man on port 16992; RPS then provisions TLS using `--tls-tunnel`. Devices that require TLS from the start take a different early path. Network and feature changes depend on the selected profile.


## What's inside

**Orientation — start here**

| Section | What you'll find |
|---|---|
| [The 60-second mental model](#the-60-second-mental-model) | The four players (RPS, RPC-Go, AMT, MPS) and how they connect. |
| [Vocabulary](#vocabulary-keep-this-open-while-reading) | One-line definitions to keep open while reading. |
| [Connection map](#connection-map) | How the cloud and managed-device components connect. |
| [The Twos](#the-twos) | Six distinctions that make the RPS/RPC-Go flow easier to remember. |
| [The whole journey](#the-whole-journey-hero-map) | All 8 stages of a first-time activation. |

**Stages of a first-time AMT activation to ACM**

| Stage | What happens |
|---|---|
| [1 — Read settings and authenticate](#stage-1--read-settings-and-authenticate) | RPS reads AMT's general settings and answers AMT's HTTP Digest challenge. |
| [2 — Activate to CCM](#stage-2--activate-to-ccm) | RPS sends a Host-Based Setup request; AMT enters Client Control Mode (CCM). |
| [3 — Provision TLS identity](#stage-3--provision-amts-tls-identity) | AMT creates a key pair and keeps the private key; RPS signs the public key and installs the TLS certificate. |
| [4 — Switch to the TLS port](#stage-4--switch-to-the-tls-port) | On the non-TLS-start path, RPC-Go reconnects through LMS from AMT port 16992 to 16993; RPS then starts the TLS tunnel. |
| [5 — Upgrade to ACM](#stage-5--upgrade-to-acm) | RPS proves its admin authority to AMT with the provisioning certificate and signed nonces; AMT enters Admin Control Mode (ACM). |
| [6 — Clean up old settings](#stage-6--clean-up-old-settings) | RPS removes stale AMT settings in a cleanup pass; this is not deactivation. |
| [7 — Configure network and features](#stage-7--configure-network-and-features) | RPS applies the profile's network and remote-management feature settings to AMT. |
| [8 — Configure CIRA](#stage-8--configure-cira) | RPS configures CIRA; AMT later opens an outbound TLS connection to MPS. |

**Concepts & reference**

| Section | What you'll find |
|---|---|
| [How activation differs when TLS is enforced](#how-activation-differs-when-tls-is-enforced) | How the connection path changes when AMT requires TLS from the start. |
| [RPS State Machine Analysis](https://github.com/intel-sandbox/rashika-rajaraman/blob/main/rps/rps-state-machine-analysis.md) | Analyze real logs and track the cleanup tunnel-reset optimization lead. |


## The 60-second mental model

```mermaid
flowchart LR
    RPS["RPS<br/>plans the setup"]:::rps
    RPC["RPC-Go<br/>relays both ways"]:::rpc
    AMT["AMT<br/>firmware being set up"]:::amt
    MPS["MPS<br/>manages afterward"]:::mps
    RPS <-->|"Cloud path via Kong"| RPC
    RPC <-->|"Device path via LMS"| AMT
    AMT -.->|"Later: CIRA to MPS"| MPS

    classDef rps fill:#5b8def,stroke:#2a4a8a,color:#ffffff;
    classDef mps fill:#9c6ade,stroke:#5a2a8a,color:#ffffff;
    classDef rpc fill:#4caf50,stroke:#2e6e32,color:#ffffff;
    classDef amt fill:#e0a040,stroke:#8a5a12,color:#ffffff;
```


## Vocabulary (keep this open while reading)

| Term | One-line meaning |
|---|---|
| **RPS** | Remote Provisioning Server — decides and drives activation. |
| **RPC-Go** | Agent on the device; relays bytes between RPS and AMT. |
| **LMS** | Local service that gives RPC-Go a socket into AMT firmware. |
| **AMT** | Intel firmware being configured (runs on the Management Engine, not the OS). |
| **MPS** | Management Presence Server — ongoing remote management. |
| **Kong** | Cloud gateway in front of RPS/MPS. |
| **Vault** | Stores secrets and certificates. |
| **WS-Man** | Web Services-Management, the SOAP/XML protocol AMT uses for management requests. |
| **WS / WSS** | WebSocket / WebSocket protected by TLS. A WebSocket is a persistent, two-way network connection. |
| **Base64** | Text encoding for bytes in JSON payloads; it is not encryption. |
| **`websocket.Dial` / `net.Dial`** | Go calls that open WebSocket / TCP connections. |
| **CCM / ACM** | Client / Admin Control Mode — AMT's managed modes. |
| **CIRA** | Device-initiated outbound connection to MPS. |
| **APF** | AMT Port Forwarding Protocol; carries management channels inside the CIRA TLS connection. |
| **Digest / nonce** | Digest is HTTP challenge-response authentication; the nonce is the fresh value AMT sends in its challenge. |


## Connection map

```mermaid
flowchart LR
     subgraph Cloud
          direction LR
        RPS["RPS"]:::rps
        Kong["Kong"]:::kong
     end
     subgraph Device["Managed device"]
          direction LR
        RPC["RPC-Go"]:::rpc
        LMS["LMS"]:::lms
        AMT["AMT"]:::amt
     end

    RPS <-->|"HTTP WebSocket<br/>JSON + base64 payload"| Kong
    Kong <-->|"WSS connection<br/>JSON + base64 payload"| RPC
    RPC <-->|"Local TCP socket<br/>Raw bytes: WS-Man / TLS records"| LMS
    LMS <-->|"AMT TCP connection<br/>Raw bytes: WS-Man / TLS records"| AMT

     classDef rps fill:#5b8def,stroke:#2a4a8a,color:#ffffff;
     classDef kong fill:#8c9aa8,stroke:#4b5966,color:#ffffff;
     classDef rpc fill:#4caf50,stroke:#2e6e32,color:#ffffff;
     classDef lms fill:#75b9a2,stroke:#347c65,color:#ffffff;
     classDef amt fill:#e0a040,stroke:#8a5a12,color:#ffffff;
```

## The Twos

> **NOTE: KNOW THIS FIRST and REMEMBER THIS**

1. **Two connections from RPC-Go**

    ```mermaid
    flowchart LR
        RPC["RPC-Go<br/>connection initiator"] -->|"websocket.Dial<br/>WSS :443"| Kong["Kong"] <-->|"WebSocket :8080"| RPS["RPS"]
        RPC -->|"net.Dial<br/>TCP to LMS"| LMS <-->|"WS-Man :16992<br/>TLS :16993"| AMT["AMT"]

        classDef rps fill:#5b8def,stroke:#2a4a8a,color:#ffffff;
        classDef kong fill:#8c9aa8,stroke:#4b5966,color:#ffffff;
        classDef rpc fill:#4caf50,stroke:#2e6e32,color:#ffffff;
        classDef lms fill:#75b9a2,stroke:#347c65,color:#ffffff;
        classDef amt fill:#e0a040,stroke:#8a5a12,color:#ffffff;
        class RPS rps
        class Kong kong
        class RPC rpc
        class LMS lms
        class AMT amt
    ```

    - One connection goes to the cloud: RPC-Go dials Kong over WSS on port 443; Kong forwards WebSocket traffic to RPS on port 8080.
    - The other stays on the device: RPC-Go dials LMS over TCP; LMS connects to AMT using WS-Man on port 16992 or TLS on port 16993.
    - RPC-Go starts both connections. The device calls out; the cloud does not connect in.

2. **Two TLS layers**

    ```mermaid
    flowchart LR
        RPS["RPS"] <-->|"Plain WebSocket"| Kong["Kong"] <-->|"WSS<br/>TLS layer 1"| RPC["RPC-Go"] <-->|"TCP via LMS"| AMT["AMT"]
        RPS -.->|"E2E TLS layer 2 (both ways)"| AMT

        classDef rps fill:#5b8def,stroke:#2a4a8a,color:#ffffff;
        classDef kong fill:#8c9aa8,stroke:#4b5966,color:#ffffff;
        classDef rpc fill:#4caf50,stroke:#2e6e32,color:#ffffff;
        classDef amt fill:#e0a040,stroke:#8a5a12,color:#ffffff;
        class RPS rps
        class Kong kong
        class RPC rpc
        class AMT amt
    ```

    - WSS protects RPC-Go's connection to Kong. Kong terminates TLS; the Kong-to-RPS WebSocket is not TLS.
    - E2E TLS protects RPS-to-AMT communication through the relays; only RPS and AMT hold the session key.

3. **Two kinds of messages**

    ```mermaid
    flowchart LR
        RPS["RPS"] -->|"wsman / tls_data<br/>JSON + base64"| RPC["RPC-Go"] -->|"raw bytes"| LMS["LMS"] --> AMT["AMT"]
        RPS -.->|"control: port_switch"| RPC

        classDef rps fill:#5b8def,stroke:#2a4a8a,color:#ffffff;
        classDef rpc fill:#4caf50,stroke:#2e6e32,color:#ffffff;
        classDef lms fill:#75b9a2,stroke:#347c65,color:#ffffff;
        classDef amt fill:#e0a040,stroke:#8a5a12,color:#ffffff;
        class RPS rps
        class RPC rpc
        class LMS lms
        class AMT amt
    ```

    - **AMT-bound data:** `wsman` messages ask AMT to do something, such as set up a feature or add a certificate. RPC-Go relays them through LMS to AMT. Once the TLS tunnel is active, `tls_data` carries the encrypted bytes instead.
    - **RPC-Go control:** messages tell RPC-Go how to manage its local connection. For example, `port_switch` tells it to reconnect through LMS from AMT port 16992 to 16993; it is not sent to AMT as a WS-Man request.

4. **Two trust directions**

    - RPS checks AMT's identity.
    - AMT trusts MPS's identity for CIRA.

5. **Two AMT control modes**

    - CCM comes first so RPS can manage AMT and set up TLS.
    - RPS then proves admin authority with the provisioning certificate, allowing AMT to move to ACM.

6. **Two TLS/CIRA certificates, plus one for ACM**

    - The AMT TLS certificate identifies AMT to RPS.
    - AMT trusts the MPS root certificate to verify MPS for CIRA.
    - The separate provisioning certificate authorizes the ACM upgrade.


## The whole journey (hero map)

```mermaid
flowchart LR
    A["1<br/>Auth"]:::plain --> B["2<br/>CCM"]:::plain --> C["3<br/>TLS certs"]:::plain --> D["4<br/>Port switch<br/>non-TLS start only"]:::switch --> E["5<br/>ACM"]:::tls --> F["6<br/>Cleanup"]:::tls --> G["7<br/>Network &<br/>Features"]:::tls --> H["8<br/>CIRA"]:::tls

    classDef plain fill:#eef4ff,stroke:#5b8def,color:#1b2a4a;
    classDef switch fill:#fff4e5,stroke:#e0a040,color:#4a3312;
    classDef tls fill:#eafbea,stroke:#4caf50,color:#14401b;
```

**Transport colours — non-TLS-start `--tls-tunnel` route only:**

- **Blue:** HTTP/WS-Man over port 16992.
- **Orange:** Port-switch boundary.
- **Green:** TLS over port 16993.
- **TLS-enforced devices:** Begin on port 16993 and take a different route through the early stages.

> **Routing note:** Stage diagrams simplify the path. RPS-to-RPC-Go traffic passes through Kong; RPC-Go-to-AMT traffic passes through LMS. See [The Twos](#the-twos).


## Stage 1 — Read settings and authenticate

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    RPS->>AMT: Get AMT_GeneralSettings
    AMT-->>RPS: 401 + WWW-Authenticate Digest challenge
    RPS->>AMT: Retry with Authorization Digest response
    AMT-->>RPS: Settings ✓
```

- AMT returns `401` + `WWW-Authenticate: Digest`, a challenge containing a nonce (a freshness value).
- RPS uses the AMT username, password, and nonce to compute a Digest response in its `Authorization` header, then retries the settings request.

`State: GET_GENERAL_SETTINGS → CHECK_DIGEST_REALM`

<details>
<summary>Go deeper: code + digest mechanics</summary>

The `getGeneralSettings` actor sends `Get AMT_GeneralSettings`. A `401` is handled by the shared error machine in [error.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/error.ts): `isUnauthorized` → `addAuthorizationHeader` installs the `Www-Authenticate` digest challenge on the device's `connectionParams`; `unauthCount` with `isMaxRetries (< 3)` bounds retries. See [activation.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/activation.ts).
</details>


## Stage 2 — Activate to CCM

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    RPS->>AMT: Setup (HostBasedSetupService)
    AMT-->>RPS: Now in CCM ✓
```

*One setup command moves AMT into Client Control Mode — a stepping stone to ACM. On TLS-enforced devices, RPS already uses a TLS tunnel for this stage.*

`State: SETUP (actor sendClientSetup)`

<details>
<summary>Go deeper: the TLS-enforced fork</summary>

`SETUP` invokes `sendClientSetup` → `IPS.HostBasedSetupService.Setup(2, password)`. With `--tls-tunnel` on a non-TLS-start device, activation reaches CCM before provisioning TLS and upgrading to ACM. TLS-enforced devices establish a tunnel first and take a different branch. See [activation.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/activation.ts).
</details>

> **Note this:** CCM is an intermediate state before TLS provisioning and ACM on the non-TLS-start route.


## Stage 3 — Provision AMT's TLS identity

```mermaid
sequenceDiagram
    participant Vault
    participant RPS
    participant AMT
    RPS->>Vault: Read MPS CA key + cert
    RPS->>AMT: Install MPS CA cert as trusted root
    RPS->>AMT: Generate key pair
    Note over AMT: Keeps private key
    AMT-->>RPS: Give public key
    Note over RPS: Add public key to AMT cert<br/>Sign with MPS CA key
    RPS->>AMT: Install signed AMT cert + TLS settings
    Note over AMT: Stores AMT cert locally
    RPS->>AMT: Commit changes
```

On the non-TLS-start route, this provisioning uses port 16992. TLS-enforced devices already have a TLS connection and provision over that instead.

`Machine: tls.ts`

<details>
<summary>Go deeper: the cert states and who holds what</summary>

In [tls.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/tls.ts): `ENUMERATE/PULL_PUBLIC_KEY_CERTIFICATE` → `ADD_TRUSTED_ROOT_CERTIFICATE` → `GENERATE_KEY_PAIR` → enumerate/pull `AMT_PublicPrivateKeyPair` → `addCertificate` → `TLSCredentialContext` → time sync → `TLSSettingData` → `CommitChanges`. The MPS CA material comes from Vault via `fetchMPSRootKey` in [activation.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/activation.ts). **AMT keeps the private key**; RPS only signs the public key with the MPS CA key.
</details>

> **Non-TLS-start route:** setting up TLS happens *over the non-TLS* connection — TLS isn't in effect until Stage 4.


## Stage 4 — Switch to the TLS port

```mermaid
sequenceDiagram
    participant RPS
    participant RPC as RPC-Go
    participant LMS
    participant AMT
    RPS->>RPC: port_switch control message (not WS-Man)
    RPC->>LMS: Close local TCP connection to AMT port 16992
    RPC->>LMS: Open plain TCP connection to AMT port 16993
    RPC-->>RPS: PORT_SWITCH_ACK
    Note over RPS: TLSTunnelManager drives TLS handshake
    RPS->>RPC: tls_data with TLS handshake bytes
    RPC->>LMS: Relay TLS bytes over plain TCP
    LMS->>AMT: Forward TLS handshake on port 16993
    AMT-->>LMS: TLS handshake response
    LMS-->>RPC: Relay TLS response bytes
    RPC-->>RPS: tls_data with TLS response bytes
    Note over RPS: TLS tunnel established and TLS mode enabled
```

*Only on the non-TLS-start route, RPS tells RPC-Go to reconnect its local LMS connection to port 16993, then establishes E2E TLS with AMT through the RPC-Go/LMS byte relay. TLS-enforced devices start on port 16993 and skip this switch.*

`Actors: signalPortSwitch, initializeTlsTunnelConnection`

<details>
<summary>Go deeper: this is not a WS-Man step</summary>

In [activation.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/activation.ts), `signalPortSwitch` waits for `PORT_SWITCH_ACK` before `initializeTlsTunnelConnection` starts the handshake. `TLSTunnelManager` in [common.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/common.ts) drives TLS; once connected, RPS switches subsequent WS-Man calls to the tunnel.
</details>

> **Note this:** the cloud WebSocket stays open; only the device-local port changes.


## Stage 5 — Upgrade to ACM

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    RPS->>AMT: Earlier: Get IPS_HostBasedSetupService
    AMT-->>RPS: ConfigurationNonce (firmware nonce)
    RPS->>AMT: Send provisioning cert chain leaf to root
    Note over AMT: Check chain to trusted CA
    Note over RPS: Create RPS nonce<br/>Sign both nonces with provisioning private key
    RPS->>AMT: UpgradeClientToAdmin with RPS nonce and signature
    Note over AMT: Check signature with cert public key<br/>and match firmware nonce
    AMT-->>RPS: ACM ✓
    RPS->>AMT: Set admin ACL + MEBx password
```

*Over the E2E TLS tunnel, relayed through RPC-Go and LMS, RPS proves its authority with a provisioning certificate and a signed nonce; AMT elevates to ACM.*

`States: ADD_NEXT_CERT_IN_CHAIN → UPGRADE_TO_ADMIN_SETUP → SET_MEBX_PASSWORD`

<details>
<summary>Go deeper: certificate chain + signed nonce</summary>

The firmware nonce comes from AMT's earlier Host-Based Setup Service response. RPS creates its own nonce and signs both values with the **provisioning certificate's private key**. `injectCertificate` sends the certificate chain one certificate at a time; `sendUpgradeClientToAdmin` sends the RPS nonce and signature. AMT checks the chain against a trusted root and verifies the signature with the certificate's public key. Including AMT's fresh firmware nonce prevents replaying an old signature. See [activation.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/activation.ts).
</details>

> **Note this:** the provisioning cert authorizes ACM; the separate AMT TLS leaf cert identifies the device.


## Stage 6 — Clean up old settings

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    RPS->>AMT: Read existing network, TLS, proxy, and CIRA settings
    RPS->>AMT: Remove stale Wi-Fi, 802.1x, proxy, and access-policy entries
    AMT-->>RPS: Missing policy may return HTTP 400, then continue
```

*This is a cleanup pass, not deactivation: RPS inspects existing configuration and clears stale entries before applying the profile. Enforced TLS is preserved.*

`Machine: unconfiguration.ts (REMOVECONFIG)`

<details>
<summary>Go deeper: why the 400s are expected</summary>

Cleanup reads Ethernet, Wi-Fi, 802.1x, proxy, TLS, and remote-access settings. It removes stale Wi-Fi/proxy/access entries and disables TLS only when firmware does not enforce it. Missing remote-access policies can return HTTP 400; `isExpectedBadRequest` handles that response so cleanup continues. See [unconfiguration.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/unconfiguration.ts).
</details>

> **Note this:** most of these calls are reads.


## Stage 7 — Configure network and features

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    RPS->>AMT: Read wired/Wi-Fi and proxy settings
    RPS->>AMT: Read redirection / opt-in / KVM
    RPS->>AMT: Apply only settings that differ from profile
```

*RPS applies only profile changes to AMT firmware's network and features so it can be managed after activation. Network settings help AMT use the right connection and reach MPS for CIRA when configured; feature settings determine which remote-management capabilities are enabled.*

`Machines: networkConfiguration.ts, featuresConfiguration.ts`

<details>
<summary>Go deeper: read-then-compare</summary>

[networkConfiguration.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/networkConfiguration.ts) reads `AMT_EthernetPortSettings` to identify wired/Wi-Fi interfaces. [featuresConfiguration.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/featuresConfiguration.ts) gets redirection/opt-in/KVM, runs `computeUpdates`, and only performs `SET_*`/`PUT_*` when `isRedirectionChanged` / `isOptInServiceChanged`. These stages are conditional — they don't always write.
</details>

> **Note this:** this configures AMT firmware's network/features, not the host OS.


## Stage 8 — Configure CIRA

```mermaid
sequenceDiagram
    participant RPS
    participant AMT
    participant MPS
    RPS->>AMT: Trust MPS root CA
    Note over RPS: Save MPS credentials to Vault<br/>Register device with MPS REST
    RPS->>AMT: Add MPS server
    RPS->>AMT: Add periodic and user-initiated policies
    RPS->>AMT: Bind policies to MPS
    RPS->>AMT: Enable CIRA
    RPS->>AMT: Set environment detection
    Note over AMT: Later, check if network allows CIRA
    AMT->>MPS: Open outbound TLS on configured MPS port (often 4433)
    MPS-->>AMT: Present MPS server certificate
    Note over AMT: Verify MPS cert using installed MPS root CA
    AMT->>MPS: Authenticate and establish CIRA session
    Note over AMT,MPS: AMT Port Forwarding Protocol (APF) carries management traffic over TLS
    Note over MPS: Track connected device
```

*When CIRA is configured in the profile, RPS sets it up; AMT opens the connection to MPS afterward.*

`Machine: ciraConfiguration.ts`

<details>
<summary>Go deeper: config vs connection</summary>

[ciraConfiguration.ts](https://github.com/device-management-toolkit/rps/blob/main/src/stateMachines/ciraConfiguration.ts): `ADD_TRUSTED_ROOT_CERTIFICATE` → save MPS password to Vault → `SAVE_DEVICE_TO_MPS` (REST) → `ADD_MPS` → policy rules (`AddRemoteAccessPolicyRule`) → `PUT_REMOTE_ACCESS_POLICY_APPLIESTOMPS` → `USER_INITIATED_CONNECTION_SERVICE (RequestStateChange 32771)` → environment detection. Several steps (Vault, MPS REST) are **not** WS-Man calls.
</details>

> **Note this:** the RPS log shows CIRA being *configured*; confirm the actual connection in MPS.



## How activation differs when TLS is enforced

| Step | AMT setup starts without TLS | AMT requires TLS from the start |
|---|---|---|
| Connection to AMT | HTTP on port 16992 | TLS on port 16993 |
| How RPS sends setup requests | Over HTTP before TLS is enabled | Through a TLS tunnel |
| Does RPC-Go switch AMT ports? | Yes, from 16992 to 16993 | No, it stays on 16993 |
| How RPS authenticates | AMT's HTTP Digest password challenge | AMT's TLS certificate is checked |

RPS chooses the path using AMT's reported `tlsEnforced` setting, not just its version number. AMT 19+ activation still needs live validation.
