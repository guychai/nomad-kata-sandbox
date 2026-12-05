# Sandbox Execution Architecture: Replacing `nomad exec` for Pi SDK Coding Agents

**Status:** Final Proposed Design (v2 — Hardened & Simplified after Multi-Round Architecture Council: Gemini 4 Neon, Claude Opus 5.5, GPT-6.2 Astra)  
**Design Evolution:** See [`design-history.md`](./design-history.md) for how this architecture evolved from `nomad exec` through two council rounds and a comparative stress-test against a Reverse-Connect Broker alternative.  
**Target Stack:** TypeScript/Node.js (Pi SDK + MCP Gateway), HashiCorp Nomad, HashiCorp Consul (CA + Intentions), Kata Containers 4.3.1 (`runtime-rs` + Dragonball VMM), Multi-ASG Topology (Platform ASG + Sandbox ASG), System-Level MITM Egress Proxy  

---

## 1. Executive Summary

The platform currently runs the Pi SDK and MCP gateway on a Platform ASG, lazily provisioning a Kata Containers microVM on a Sandbox ASG via the Nomad API when a conversation invokes a coding tool. While lazy isolation and the system-level MITM egress proxy provide strong security boundaries, executing coding tools over `nomad exec` introduces severe per-call latency (hundreds of milliseconds to seconds per invocation) and routes high-volume data-plane traffic through the Nomad control plane.

### Core Architectural Decisions
1. **Keep Pi's agent loop, LLM credentials, conversation state, and the MCP gateway on the trusted Platform ASG.** Only the execution backends for Pi's coding tools cross into the Kata microVM. Conversations that never invoke coding tools remain sandbox-free.
2. **Remove Nomad completely from the per-tool-call data plane.** Nomad handles only VM placement, draining, and destruction. Once migrated, revoke `alloc-exec` from the orchestrator's Nomad ACL (retain only as operator break-glass).
3. **Run an untrusted `sandboxd` daemon (PID 1) inside each Kata VM behind a trusted host-network Go `sandbox-gateway` (Nomad `system` job) on each Sandbox ASG node.** `sandboxd` serves native filesystem/search operations in-process and spawns fresh `bash` subprocesses directly—eliminating Nomad/containerd/kata-agent exec overhead per call.
4. **Keep sandboxes completely out of Consul.** Zero per-sandbox catalog entries, zero Envoy sidecars inside Kata VMs, and zero Nomad/Consul/Vault tokens or workload identities inside the guest.
5. **Direct forward mTLS over pooled HTTP/2 gRPC using Nomad-rendered Consul certificates (`caLeaf` / `caRoots`), with no Envoy transparent proxy on the data plane.** Both the Node.js orchestrator and host-network Go `sandbox-gateway` load short-lived Consul-issued leaf certificates rendered and automatically rotated by Nomad `template` blocks. `sandbox-gateway` terminates mTLS directly, enforces Consul Intentions via the local Consul agent authorize API, and reaches local `sandboxd` instances over **host-local TCP (`< 1024`)** locked down by host `nftables` (`meta skuid sandbox-gw`) and gateway TLS client-certificate verification (zero long-lived secrets in the guest).
6. **Eliminate cold-start stalls with a clean, never-reused warm pool of parameterized `batch` dispatches.** Each VM has an independent lifecycle, so scaling down or rolling out a new sandbox image never evicts an active user coding session.
7. **Firewall-constrained alternative (Section 4.2):** Only if security/network policy strictly forbids opening a single static Platform SG → Sandbox SG host port, swap the cross-ASG hop to a **host-side** reverse-connect gateway dialing a platform broker (keeping Kata VMs 100% out of Consul).

---

## 2. Problem Diagnosis: Why `nomad exec` Is Slow (and Risky)

### 2.1 Anatomy of a Single Warm Tool Call Today
Even when a sandbox allocation is already running, every `read`, `edit`, `grep`, `find`, `ls`, or `bash` invocation currently pays:
1. **Per-call connection and auth setup:** A fresh WebSocket + TLS handshake to the Nomad HTTP API, ACL token resolution, and `alloc-exec` capability validation (plus any extra job/alloc lookup round trips).
2. **Nomad server control-plane hops:** Streaming RPC is proxied through Nomad servers to the server holding the target Nomad client's yamux session, then forwarded to the client. Data-plane bytes compete directly with Raft consensus, the single-threaded leader plan applier, client heartbeats, and blocking queries—creating a correctness risk (missed heartbeats → allocations marked lost) under concurrency.
3. **Host runtime & guest spawn overhead:** Nomad client → task driver → containerd/Docker → `containerd-shim-kata-v2` (`runtime-rs`) → ttrpc over vsock to `kata-agent` → OCI process spec construction, namespace/cgroup join, and `sh -c ...` spawn inside the guest.
4. **Return framing overhead:** Stdout/stderr travel back as JSON frames with base64-encoded payloads (~33% wire bloat, per-hop CPU overhead, small frames, weak backpressure).
5. **Agent fan-out amplification:** Pi's `edit` performs read + write (multiple execs); a coding turn with 25–40 tool calls executes this entire chain 40–60 times.

### 2.2 Separating Warm Calls from Cold Starts (Phase 0 Instrumentation)
Before cutting over, instrument warm calls and cold starts independently to establish a clean baseline:
- **Warm-call spans (same ready allocation):** Benchmark a no-op command, a representative file read, and a large-output command. Record connection setup, time to first byte (TTFB), total completion time, bytes transferred, exec count per Pi tool invocation, and whether the client hit a Nomad server vs. direct client.
- **Cold-start spans (first coding tool in a conversation):** Separately measure job submit → evaluation/placement, placement → driver start, image pull, Kata/Dragonball guest boot, CNI/egress setup, workspace hydration, and tool readiness.

---

## 3. Target Architecture

```text
 Platform ASG (Trusted)                           Sandbox ASG
┌─────────────────────────────────────┐          ┌────────────────────────────────────────────────┐
│ Orchestrator Replicas (Node + Pi)   │          │ sandbox-gateway (Nomad system job, host netns) │
│  • Pi SDK loop + LLM API keys       │  mTLS    │  • Go binary terminating Consul-issued mTLS    │
│  • Conversation state               │  gRPC    │    (caLeaf / caRoots via Nomad template)       │
│  • MCP Gateway & credentials        │─────────▶│  • Enforces Consul Intention authorize API     │
│  • Nomad template: caLeaf/caRoots   │  HTTP/2  │    + strict-equality binding fence (gen == N)  │
│    hot-reloaded into SecureContext  │ (1 port) │  • Re-enforces output caps, timeouts, audit    │
│  • Pooled HTTP/2 client per node    │          │         │                                      │
│                                     │          │         │ Host-local TCP (< 1024)              │
│ Postgres (Source of Truth):         │          │         │ • host nftables: meta skuid locked   │
│  conversation → {alloc,node,ip,gen} │          │         │ • TLS client-cert verified by guest  │
│                                     │          │         ▼                                      │
│ Pool Controller (Leader-elected):   │          │ ┌── Kata 4.3.1 / Dragonball VM (Untrusted) ──┐ │
│  • Nomad API for lifecycle ONLY     │          │ │ sandboxd (PID 1, static Go/Rust binary)    │ │
│  • Event stream (topic=Allocation)  │          │ │  • Native FS/ripgrep ops + bash subprocess │ │
│  • Dispatches batch warm-pool VMs   │          │ │  • Small in-memory call_id ring buffer     │ │
└─────────────────────────────────────┘          │ │  • ZERO secrets/tokens/Consul identity     │ │
                                                 │ └─────────────────────┬──────────────────────┘ │
                                                 │                       │ tap/veth (anti-spoof)  │
                                                 │                       ▼                        │
                                                 │       Host nftables / DOCKER-USER (deny-all)   │
                                                 │                       │ TPROXY/REDIRECT 80/443 │
                                                 │                       ▼                        │
                                                 │           System MITM Egress Proxy             │
                                                 │        + Host-Local Allowlist DNS (port 53)    │
                                                 └────────────────────────────────────────────────┘
```

### Component Responsibilities & Trust Boundaries

| Component | Tier | Trust Level | Responsibilities |
|---|---|---|---|
| **Orchestrator (Pi SDK + Node)** | Platform ASG | Trusted | Runs agent loop, holds LLM keys & MCP gateway credentials, drives conversation state, holds single-replica conversation lease, computes `edit` diffs, signs short-lived binding tokens, hot-reloads Nomad-rendered `caLeaf`/`caRoots`. |
| **Postgres** | Platform / Data | Trusted | Source of truth for `conversation → sandbox` bindings (`alloc_id`, `node`, `guest_ip`, `lease_generation`, `state`), warm-pool claims, and pre-dispatch `call_id` records. |
| **Pool Controller** | Platform ASG | Trusted | Watches Nomad Allocation event stream; dispatches clean parameterized `batch` VMs per shape/AZ; stops VMs on release, TTL expiry, and node drain; reconciles orphans. |
| **`sandbox-gateway`** | Sandbox ASG (`system` job, host netns) | Trusted (Host) | Go daemon on host networking; terminates Consul-issued mTLS directly (`caLeaf`/`caRoots` via Nomad template); checks Consul Intention authorize API + strict-equality lease fence; proxies gRPC to local `sandboxd`; enforces byte/time caps; pushes per-IP policy updates to egress proxy at bind/unbind time. |
| **`sandboxd`** | Inside Kata VM (PID 1) | **Untrusted** | Static Go/Rust binary baked into sandbox image; reaps zombies; executes FS/search primitives in-process and `bash` as fresh subprocesses; verifies gateway TLS client cert against baked-in public CA; maintains small in-memory `call_id` ring buffer. |
| **System Egress Proxy + Local DNS** | Sandbox ASG (`system` job) | Trusted (Host) | Enforces per-sandbox domain allowlist via SNI/`Host` re-resolution, blocks DNS tunneling, injects scoped JIT credentials, holds MITM root CA private key outside all guests. |

### Why Pi and MCP Stay on the Platform ASG
- **Preserves lazy VM provisioning:** Pure-chat messages and non-coding MCP tool calls never touch the Sandbox ASG.
- **Zero secret exposure to untrusted code:** LLM API keys, OAuth/API tokens for MCP servers, and multi-tenant user records never cross into the Kata guest.
- **Simpler state & failover:** Conversation history, streaming UI connections, and tool-loop leases remain centralized on the Platform ASG. (If a workspace-dependent MCP operation needs files from the VM, it invokes the same `SandboxClient` binding.)

---

## 4. Data Plane Design

### 4.1 Primary Cross-ASG Transport: Direct Forward mTLS (Host-Network `sandbox-gateway`)

Rather than using Consul Transparent Proxy (`DialedDirectly = true`)—which forces `sandbox-gateway` into a bridge network namespace with Envoy, breaks host-netns `meta skuid` matching, and conflicts with non-routable Nomad bridge IPs—both ends terminate Consul-issued mTLS directly using certificates managed and rotated by Nomad:

1. **Sandbox ASG (`sandbox-gateway`, Go, host network mode):**
   - Deployed as a Nomad `system` job on the `sandbox` node pool, listening on one fixed host port (e.g., `TCP 9443`).
   - A Nomad `template` block renders Consul Connect's `caLeaf` (`sandbox-gateway`) and `caRoots` onto tmpfs/disk and signals/reloads the daemon automatically on certificate rotation.
   - On incoming mTLS connections, `sandbox-gateway` verifies the client's SPIFFE URI SAN against `caRoots` and calls the local Consul agent's `/v1/agent/connect/authorize` endpoint (short-TTL cached) so **Consul Intentions remain the authoritative allow/deny policy**.
2. **Platform ASG (`orchestrator`, Node.js):**
   - A Nomad `template` block renders Consul Connect's `caLeaf` (`orchestrator`) and `caRoots` onto disk (Nomad handles all renewal/rotation—no custom Consul API polling in Node.js).
   - Node.js watches the rendered PEM files and hot-reloads them into a `tls.SecureContext` (~40 lines of code), verifying the server's SPIFFE URI SAN matches `sandbox-gateway`.
   - Each orchestrator replica maintains a small pool of long-lived multiplexed HTTP/2 gRPC connections—at most one connection per sandbox node (`O(sandbox_nodes)`), dialing the owning sandbox node's routable host `IP:9443` directly.

#### Strict-Equality Lease Fencing & Node Ownership
Because every `sandbox-gateway` instance shares the same `sandbox-gateway` SPIFFE identity, mTLS proves *service membership*, not *which specific node* owns the allocation. To eliminate misrouting and stale-replica split-brain races:
1. **Single active loop per conversation:** Exactly one orchestrator replica drives a conversation under a lease with a monotonic `lease_generation`.
2. **Acknowledge fence *before* activating new holder:** On initial bind or lease transfer (`generation = N`), the control plane calls `sandbox-gateway.SetFence(alloc_id, generation=N)` and waits for acknowledgment *before* allowing the new lease holder to issue tool calls.
3. **Strict equality check on every RPC:** Each tool RPC carries a short-lived signed capability JWT `{alloc_id, node_id, conversation_id, lease_generation, exp}`. `sandbox-gateway` verifies the signature, confirms `node_id == self`, confirms `alloc_id` is bound locally, and enforces **strict equality (`token.lease_generation == active_generation`)**—not `>=`, which would allow a superseded lease holder to slip calls through before the gateway learned of a transfer.
4. **Gateway restart safety:** If `sandbox-gateway` restarts and loses in-memory fence state, it refuses tool RPCs for unknown allocations with a retryable `FENCE_REQUIRED` error, prompting the orchestrator to revalidate the binding against Postgres and reinstall the active fence.

### 4.2 Firewall-Constrained Alternative: Host-Side Reverse-Connect Broker (Option B)
Adopt this alternative **only if** organizational or network policy strictly forbids opening even one static Platform SG → Sandbox SG port to `sandbox-gateway`:
- Keep the **trusted host-side `sandbox-gateway`** on every sandbox node and keep Kata VMs **100% out of Consul** (never put an Envoy sidecar or mesh token inside the Kata VM).
- Have the host-side `sandbox-gateway` open a persistent outbound bidirectional gRPC stream over a standard Consul Connect upstream to a replicated `sandbox-broker` service on the Platform ASG, authenticating with a **node-scoped credential** (verifying that the relay actually owns the node where each allocation was placed).
- Track `node → {owning_broker, stream_epoch}` in Redis with epoch-conditioned renewals/deletions (so a stale owner cannot overwrite or delete a newer stream's entry), authenticate broker-to-broker peer forwarding, and retain the exact same `call_id` + `indeterminate` failure semantics (Section 4.5) across broker rolling deploys.

---

### 4.3 Host Gateway ↔ Kata Guest Transport

**Primary Choice: Host-Local TCP to the Allocation's Private CNI IP**

Running `sandbox-gateway` on host networking avoids coupling to Kata/containerd internal socket paths (`/run/kata/<sandbox-id>/...`), avoids expanding host privilege surface over containerd sockets, and avoids exposing `kata-agent`'s vsock management port to a parser of untrusted guest data.

#### Three Mandatory Hardenings for Host-Local TCP
1. **Host `nftables` UID lock & teardown fencing:** Because `sandbox-gateway` runs in the **host network namespace**, `nftables` `meta skuid sandbox-gw` reliably restricts TCP initiation to `guest_ip:<control_port>` to the gateway process alone. Fence each TCP connection to its allocation incarnation and forcibly close/invalidate connections on teardown *before* CNI IP reuse.
2. **Privileged port binding (`< 1024`):** `sandboxd` binds a privileged port (e.g., `TCP 944`) as PID 1 before spawning unprivileged tool processes (`uid=1000`, `NoNewPrivs`). If `sandboxd` ever crashes, non-root guest code cannot squat on the listener.
3. **Mandatory gateway TLS client-cert authentication (zero long-lived guest secrets):**
   - Bake only the **public CA certificate** for `sandbox-gateway` client certs into the read-only sandbox image.
   - `sandboxd` generates an ephemeral self-signed TLS keypair in memory on boot (transport encryption without baking any long-lived secret into the VM) and **requires** a valid `sandbox-gateway` client certificate on every connection.
   - Untrusted processes inside the guest cannot drive `sandboxd` over localhost or the guest IP because they do not possess the gateway's client private key.
   - *(Terminology note: This is client-authenticated TLS, not symmetric mutual-identity mTLS—the gateway authenticates the VM via host-enforced CNI IP + per-tap anti-spoofing + allocation incarnation fencing.)*

*(Hybrid vsock remains strictly a future option for airgapped/no-network VMs, behind a narrowly privileged broker that permits only `sandboxd`'s port.)*

---

### 4.4 `sandboxd` Protocol & Pi SDK Integration

Replace the execution backend behind Pi's coding tools with a `SandboxClient` speaking gRPC over the pooled HTTP/2 channel.

#### Recommended v1 RPC Surface
| RPC | Execution Model in `sandboxd` | Notes |
|---|---|---|
| `ReadFile(path, offset, limit)` | In-process file I/O | Confined to workspace root (reject symlink/path escapes); returns `sha256` content hash for CAS edits. |
| `WriteFile(path, bytes, if_match_sha256)` | In-process write + atomic rename | Verifies `if_match_sha256` before atomic `rename()` inside workspace. Serializes cooperating writes. |
| `Stat` / `ReadDir` / `Glob` | In-process syscalls | Sub-millisecond; zero shell fork. |
| `Grep(pattern, path, flags)` | In-guest `ripgrep` (`rg`) or native search | Bounded result count & byte cap; respects `.gitignore`. |
| `Exec(call_id, cmd, cwd, env, timeout)` | Fresh `bash -c` subprocess in dedicated process group | Streams separate `stdout`/`stderr` chunks with flow control; cancellation sends `SIGTERM` → `SIGKILL` to the entire process group (`-pgid`). |
| `Bind(workspace_spec, env)` | One-time initialization | Hydrates workspace (git clone through egress proxy or object-store snapshot restore) and marks VM ready. |
| `Ping()` | Liveness check | Used by `sandbox-gateway` / pool controller to confirm a freshly booted warm VM is ready before admitting it to the pool. |

#### Key Design Rules
- **Keep `edit` logic in Pi on the orchestrator:** `ReadFile` → apply Pi's exact diff/patch logic → `WriteFile(if_match=sha256)`. This guarantees 100% parity with upstream Pi behavior across SDK upgrades. *Caveat:* `if_match` provides optimistic concurrency among cooperating tool writes, not against an arbitrary background `bash` command racing between hash check and rename.
- **Stateless `bash` per call (no persistent PTY):** Persistent PTYs merge `stdout`/`stderr`, rely on fragile sentinel parsing, break process-group cancellation, and leak broken shell state across turns. Fresh process spawn inside an already-booted Kata VM costs ~1–2 ms.
  - *Optional stateful-UX enhancement:* If you later want `cd` and `export` to carry across calls without using a PTY, have `sandboxd` emit final `cwd` and exported env diffs on a dedicated side file descriptor (e.g., FD 3) at command exit and let the orchestrator pass them as explicit `cwd`/`env` on the next `Exec`.
- **Double-enforce limits:** `sandboxd` truncates outputs (head/tail byte & line caps) and enforces timeouts, and **`sandbox-gateway` + orchestrator re-enforce those same caps and timeouts**. Never trust guest-reported framing, byte lengths, or exit codes for any security or billing decision.
- **Deferred until measured need:** Explicit background dev-server handles (`StartJob`/`AttachJob`/`Signal`) can be added cleanly later without changing the synchronous `Exec` contract.

---

### 4.5 Idempotency, Disconnects, and Failure Semantics

Combine a **small in-memory guest ring buffer** with **explicit `indeterminate` reporting** on the platform:

1. **Pre-dispatch persistence:** Before dispatching a mutating tool call (`Exec`, `WriteFile`), the orchestrator generates a random 128-bit `call_id` and persists `(conversation_id, lease_generation, call_id, request_digest, status='in_flight')`.
2. **Guest-side reservation & bounded in-memory ring buffer:**
   - On receiving `call_id`, `sandboxd` atomically reserves `(lease_generation, call_id, request_digest)` *before* starting execution.
   - Duplicate dispatches with the same key coalesce onto the running stream or replay the buffered result; digest mismatches are rejected.
   - Completed results are kept in a **small in-memory ring buffer** (e.g., capped at ~16 MiB total and a completion-relative TTL of 5–10 minutes, evicting by size first, then age—no tmpfs spill complexity needed). Running entries are never evicted until completion.
   - `sandbox-gateway` tracks issued `call_id`s and rejects any reattach/result for an ID it never dispatched (preventing result pre-planting by a compromised guest).
3. **Explicit `indeterminate` as the real safety net:**
   - If a network blip occurs, the orchestrator queries by `call_id` to reattach/reconcile.
   - If the entry was evicted, `sandboxd` restarted, or the VM/node was lost, the orchestrator **does not auto-replay** writes or shell commands (avoiding double `rm -rf`, duplicate `git push`, etc.). It surfaces an explicit `indeterminate` tool error to the LLM so the model can inspect state safely.
   - Automatic retry is permitted **only** for strictly read-only, idempotent calls (`ReadFile`, `Stat`, `ReadDir`, `Glob`, `Grep`).

---

## 5. Networking, Consul, and Security Hardening

**Threat Model:** Assume an attacker achieves **root inside the Kata guest VM** (with their own guest kernel). Kata isolates the guest from the host kernel; host-level networking and IAM/ACL boundaries must isolate the guest from the rest of your infrastructure.

### 5.1 Nomad Isolation
- **Dedicated node pools:** Partition nodes into `platform` and `sandbox` node pools so workloads cannot cross-schedule.
- **Dedicated namespace:** Run sandboxes in a `sandboxes` Nomad namespace.
- **Container driver:** Prefer the **`containerd` driver** for Kata 4.3.1. If running Kata through Nomad's Docker driver, Docker manages host `iptables` chains—place all host containment rules in `DOCKER-USER` and test rule ordering explicitly after daemon restarts.
- **Least-privilege orchestrator ACL:** Grant `submit-job`, `read-job`, and `alloc-lifecycle` on `sandboxes` only. **Remove `alloc-exec`** once migration is verified.
- **Zero ambient identity in sandbox job specs:** Every sandbox job MUST omit:
  - `service` and `connect` blocks
  - `vault` and `consul` blocks
  - `template` blocks reading Vault/Consul
  - Nomad workload identity (`identity { file = false, env = false }`)
  - Nomad Task API socket access  
  *(Kata shares alloc/secrets directories into the guest via virtio-fs; anything rendered there is immediately accessible to guest root.)*

### 5.2 Consul & Intentions
- **Mesh/CA identities:** Only trusted services (`orchestrator`, `mcp-gateway`, `pool-controller`, `sandbox-gateway`, and optionally `egress-proxy-policy`) hold Consul Connect leaf certificates. Sandboxes never appear in Consul.
- **Sandbox-node Consul agent hardening:** Scope agent ACL token strictly to `node "<self>" write` and `service "sandbox-gateway" / "egress-proxy" write`. Bind Consul HTTP API to loopback/UDS only with `verify_incoming = true`.
- **Default-deny Consul Intentions:**

| Source Service | Destination Service | Action | Purpose |
|---|---|---|---|
| `*` | `*` | **Deny** | Default-deny baseline |
| `orchestrator` | `sandbox-gateway` | **Allow** | Direct forward tool RPCs |
| `pool-controller` | `sandbox-gateway` | **Allow** | Warm-pool health probes, fencing, egress policy push |
| `orchestrator` | `mcp-gateway` | **Allow** | External MCP tool execution |
| `sandbox-gateway` | `*` | **Deny** | Compromised gateway cannot pivot back into platform services |

### 5.3 Host Containment (`nftables` / `DOCKER-USER`) & Security Groups
Security Groups enforce boundaries at the EC2 host level, not per microVM. **Host-level firewalling on sandbox nodes is the mandatory per-VM containment layer and must be deployed *before* the first untrusted canary:**
- **Security Groups:**
  - Platform SG → Sandbox SG: allow **only** the single static `sandbox-gateway` host port (e.g., `TCP 9443`).
  - Sandbox SG → Platform SG: **none** (except standard Nomad/Consul agent traffic to Nomad/Consul servers).
- **Host firewall rules on sandbox bridge/tap interfaces (or `DOCKER-USER` if on Docker):**
  - **Default-deny** all forwarded traffic from the sandbox subnet.
  - **Per-tap/veth anti-spoofing:** Accept only packets matching the allocation's exact `ip saddr == <alloc_ip>` and assigned MAC address (prevents guest root from spoofing another tenant's IP to steal their egress credentials).
  - **Allow ONLY:**
    - `TCP 80, 443` (and any explicitly supported egress ports) transparently redirected (`TPROXY` / `REDIRECT`) to the local system egress proxy.
    - `UDP/TCP 53` to a host-local allowlist-only DNS resolver.
    - Inbound `TCP <sandboxd_port>` initiated strictly by `meta skuid sandbox-gw` in the host netns (plus established/related return packets).
  - **Explicitly drop:**
    - AWS IMDS `169.254.169.254` (and enforce IMDSv2 hop limit = `1` on sandbox ASG launch templates).
    - Sandbox-to-sandbox east-west traffic.
    - All VPC CIDRs and host control-plane ports (`4646–4648`, `8300–8302`, `8500–8503`, gateway/proxy admin ports).
    - `UDP 443` (forces HTTP/3 / QUIC to fall back to TCP through the MITM proxy).
    - All IPv6 traffic (unless explicitly mediated by the same proxy/anti-spoofing pipeline).

### 5.4 Preserving MITM Egress Proxy Guarantees Under Guest Root
1. **No NAT collapse before attribution:** Verify that the egress proxy sees each allocation's distinct, anti-spoofed source IP (or interface metadata) *before* any host masquerade/NAT, and keys allowlists + credential injection on `(alloc_ip, lease_generation)`.
2. **Proxy re-resolves upstream from SNI/`Host`:** Ignore the guest-supplied destination IP completely and require `TLS SNI == HTTP Host / :authority`. Without this, a guest can connect to an arbitrary attacker IP while presenting an allowlisted SNI.
3. **Allowlist-only local DNS resolver:** Return valid answers (or a sinkhole IP, since the proxy re-resolves) *only* for allowlisted domains, and `NXDOMAIN` for everything else. This closes DNS exfiltration/tunneling and makes blocked domains fail fast.
4. **CA private key strictly outside the guest:** The guest receives only the public root CA cert, pre-configured across toolchains (`update-ca-certificates`, `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS`, `GIT_SSL_CAINFO`). Deleting the CA inside the guest only breaks the guest's own TLS—it cannot bypass the proxy.
5. **Confused-deputy defense on credential injection:** Scope injected credentials per conversation, per destination domain, and where possible per HTTP method/path prefix, using short-lived JIT tokens. Even though the guest cannot read the injected secret directly, it can issue requests to allowed endpoints that receive it.

---

## 6. Cold-Start Mitigation, Warm Pool, and Kata 4.3.1 Tuning

### 6.1 Warm Pool Design: Parameterized `batch` Dispatches
> **Critical Pitfall:** Do **not** run a single Nomad `service` job with `count = N` where idle warm VMs and actively-bound user conversations share the same task group. Scaling `count` down or rolling out a new sandbox image causes Nomad's scheduler to stop *arbitrary* allocations—killing active coding sessions.

**v1 Design: Parameterized `batch` Job per VM**
- Define a parameterized `batch` job template per sandbox shape (CPU/RAM/image) with `restart { attempts = 0 }` and `reschedule { attempts = 0 }` (a dead VM is a dead sandbox—never auto-resurrect it).
- A leader-elected pool controller watches Nomad's Allocation event stream (`topic=Allocation`) and dispatches clean VMs via `nomad job dispatch` to maintain `K` idle warm VMs per shape/AZ (admitting each VM into Postgres only after `sandbox-gateway` confirms `sandboxd.Ping()`).
- **Safe scale-down:** Stop *only* idle (unclaimed) dispatched jobs.
- **Zero-disruption image rollouts:** Update the parameterized job template; new dispatches immediately boot the new image while bound VMs finish their conversations naturally.
- **Clean release:** Stop the dispatched job on conversation release/TTL; tune Nomad `job_gc_threshold` for timely GC.
- *(Future scale-up path: Only if production Raft metrics show per-conversation dispatch churn becoming material, migrate to fixed-size, versioned draining `service` cohorts keyed by `<shape>-<image-rev>-<cohort>`.)*

### 6.2 One-Way Bind Flow & Sandbox Lifecycle
1. **Boot state:** Every warm VM starts with empty ephemeral storage, healthy `sandboxd`, and **deny-all** egress policy.
2. **Atomic claim & bind (on first coding tool call):**
   - Orchestrator atomically claims an idle VM in Postgres (`conversation_id`, `lease_generation = 1`). Concurrent first calls for the same conversation converge on the same binding.
   - `sandbox-gateway` installs and acknowledges `active_generation = 1` and pushes the conversation's egress allowlist + credential profile for `(alloc_ip, lease_generation)` to the local egress proxy.
   - `sandbox-gateway` calls `sandboxd.Bind(...)` to hydrate `/workspace` (e.g., git clone through the proxy or snapshot restore from object storage).
   - Mark binding `ready`. If any step fails, revoke proxy policy and destroy the allocation.
3. **Idle TTL & hard max lifetime:**
   - **Idle TTL (~30 minutes without tool calls):** Fence new calls, snapshot `/workspace` (e.g., `zstd` tarball or git bundle + dirty diff) to object storage through `sandbox-gateway`, revoke proxy policy, and destroy the VM. On resume, claim a fresh warm VM and restore `/workspace`.
   - **Hard max lifetime (8–24 hours):** Unconditional teardown and workspace snapshot to bound blast radius and prevent host drift.
   - **Never reuse a VM across conversations.** Unbinding always means destroying the VM and its ephemeral storage.
   - **Planned node drain / ASG termination:** Close affected nodes to new claims and emit a gateway draining signal so orchestrators snapshot and end active sessions before the drain deadline.
   - **Two-way reaper:** Periodically reconcile Postgres records against Nomad allocations to clean up both orphaned VMs and dangling DB rows.

### 6.3 Kata Containers 4.3.1 (`runtime-rs` + Dragonball VMM) Specifics
- **Bake sandbox images into the Sandbox AMI:** Image pulls are often the largest cold-start term. Prefer one pre-baked devbox image per hardware shape over many bespoke images.
- **Benchmark `/workspace` I/O explicitly:** Dragonball runs `virtio-fs` inline (no separate `virtiofsd`), which works well for read-only toolchain layers, but metadata-heavy coding workloads (`npm ci`, `cargo check`, `git status`) can drag on `virtio-fs`. Benchmark `npm ci` and `git status` on your real repos comparing `virtio-fs` vs. a **guest block-mounted ext4 `/workspace`** (e.g., ephemeral `virtio-blk`). Note that a block-backed container image snapshotter alone does not cover a bind-mounted workspace.
- **Account for VMM + guest kernel memory overhead in Nomad:** Nomad task `resources.memory` tracks the container allocation, not the Dragonball VMM, guest kernel, or `kata-agent`. Measure host-side peak RSS at target concurrency and either pad task memory or raise Nomad client `reserved.memory` to prevent host OOM kills. Skip Dragonball CPU/memory hotplug for now since Nomad does not dynamically account for it.
- **Deferred optimizations (only after metrics justify them):**
  - **Dragonball VM Templating (`hypervisor.dragonball.factory.enable_template`):** Exists in Kata 4.3.1 (`x86_64`, default `false`, `kata-ctl factory init`), but keep it **off by default**. Only benchmark later if warm-pool refill misses occur under bursts—and before enabling multi-tenant, confirm restore actually fired (`runtime-rs` silently falls back to cold boot on config mismatch), prove guest RNG/ASLR reseeding (`vmgenid`/`virtio-rng`), evaluate CoW memory side channels, and verify clean network/mount re-init.
  - **Speculative claiming:** Defer until post-warm-pool time-to-usable-workspace measurements show claim/hydration still dominates perceived first-tool latency.

---

## 7. Phased Rollout Plan & Verification Gates

| Phase | Scope | Exit Criteria / Verification Gates |
|---|---|---|
| **Phase 0: Measure** | Add tracing spans to existing `nomad exec` path (warm vs. cold) and Nomad server load metrics. | Baseline p50/p95/p99 for warm no-op, read, large-output `bash`, cold-start breakdown (through workspace ready), and execs per Pi turn. |
| **Phase 1: Hardening + Data Plane Canary** | **First**, deploy host containment (`nftables` / `DOCKER-USER` default-deny, per-tap anti-spoofing, IMDS/QUIC/VPC drops, SNI==Host + allowlist DNS, strip all Consul/Vault/workload-identity blocks from sandbox specs). **Then** ship `sandboxd` (PID 1), host-network Go `sandbox-gateway` (`caLeaf`/`caRoots` mTLS + Consul authorize API + strict-equality fencing), and Node `SandboxClient` on 1 canary sandbox node. Cut over `read`/`write`/`edit`/`ls`/`find`/`grep` first, then `bash` with in-memory `call_id` ring buffer + `indeterminate`. Keep `nomad exec` behind a flag during canary. | Red-team pass from **guest root** passes *before* untrusted traffic (no IP spoofing, no IMDS/VPC/Consul/Nomad reachability, cannot dial `sandboxd` from inside guest, no MITM bypass via raw IP/QUIC/DNS). Output/truncation/exit-code parity, process-group kill, stale-generation rejection, gateway restart re-fencing, and `indeterminate` non-replay tests all pass. |
| **Phase 2: Fleet Cutover & ACL Lock** | Roll out data plane across Sandbox ASG; remove `nomad exec` fallback from default path; revoke `alloc-exec` from orchestrator Nomad ACL (operator break-glass only). | Zero Nomad API calls on per-tool hot path; single-digit ms file ops confirmed under production concurrency. |
| **Phase 3: Warm Pool & Lifecycle** | Deploy pool controller using parameterized `batch` dispatches, bind-time egress policy push, idle `/workspace` snapshot/restore, planned-drain fencing, and two-way reaper. Retire per-conversation on-demand job submission. | Zero live sessions dropped during scale-down, image rollout, and node drain; pool hit rate & time-to-usable-workspace tracked; zero VM reuse verified. |
| **Phase 4: Kata 4.3.1 Tuning** | Bake images into Sandbox AMI; benchmark `virtio-fs` vs. block-mounted `/workspace`; tune Nomad VM memory overhead reservations; revisit optional enhancements (FD-3 env/cwd carry-over, dev-server `StartJob`, cohorts, or Dragonball templating) only if metrics warrant. | Measurable speedup on `npm ci` / `git status`; zero host OOMs at target sandbox density. |
