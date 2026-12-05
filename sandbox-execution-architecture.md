# Sandbox Execution Architecture: Replacing `nomad exec` for Pi SDK Coding Agents

**Status:** Design Proposal (Synthesized from 3-Model Architecture Council: Gemini 4 Neon, Claude Opus 5.5, GPT-6.2 Astra)  
**Target Stack:** TypeScript/Node.js (Pi SDK + MCP Gateway), HashiCorp Nomad, HashiCorp Consul (Service Mesh + Intentions), Kata Containers 4.3.1 (`runtime-rs` + Dragonball VMM), Multi-ASG Topology (Platform ASG + Sandbox ASG), System-Level MITM Egress Proxy  

---

## 1. Executive Summary

The platform currently runs the Pi SDK and MCP gateway on a Platform ASG, lazily provisioning a Kata Containers microVM on a Sandbox ASG via the Nomad API when a conversation invokes a coding tool. While lazy isolation and the system-level MITM egress proxy provide strong security boundaries, executing coding tools over `nomad exec` introduces severe per-call latency (hundreds of milliseconds to seconds per invocation) and routes high-volume data-plane traffic through the Nomad control plane.

### Core Architectural Decisions
1. **Keep Pi's agent loop, LLM credentials, conversation state, and the MCP gateway on the trusted Platform ASG.** Only the execution backends for Pi's coding tools cross into the Kata microVM. Conversations that never invoke coding tools remain sandbox-free.
2. **Remove Nomad completely from the per-tool-call data plane.** Nomad handles only VM placement, draining, and destruction (`alloc stop` / job stop). Once migrated, revoke `alloc-exec` from the orchestrator's Nomad ACL (retain only as operator break-glass).
3. **Run an untrusted `sandboxd` daemon (PID 1) inside each Kata VM behind a trusted per-node `sandbox-gateway` (Nomad `system` job) on the Sandbox ASG.** `sandboxd` serves native filesystem/search operations in-process and spawns fresh `bash` subprocesses directly—eliminating Nomad/containerd/kata-agent exec overhead per call.
4. **Keep sandboxes completely out of Consul.** Zero per-sandbox catalog entries, zero Envoy sidecars inside Kata VMs, and zero Nomad/Consul/Vault tokens or workload identities inside the guest. Consul Intentions protect only the trusted host-to-host control plane (`orchestrator → sandbox-gateway`).
5. **Connect Platform → Sandbox directly over pooled HTTP/2 gRPC with mTLS** via Consul Transparent Proxy (`DialedDirectly = true` on `sandbox-gateway`), and connect `sandbox-gateway → sandboxd` over **host-local TCP** locked down by host `nftables` (`meta skuid`), privileged port binding (`< 1024`), and gateway TLS client-certificate verification (zero long-lived secrets in the guest).
6. **Eliminate cold-start stalls with a warm pool of clean, never-reused Kata VMs** using either parameterized `batch` dispatches (default for low–moderate churn) or fixed-size versioned `service` cohorts (high churn)—avoiding single shared-count `service` jobs that kill live user sessions on scale-down or image rollouts.

---

## 2. Problem Diagnosis: Why `nomad exec` Is Slow (and Risky)

### 2.1 Anatomy of a Single Warm Tool Call Today
Even when a sandbox allocation is already running, every `read`, `edit`, `grep`, `find`, `ls`, or `bash` invocation currently pays:
1. **Per-call connection and auth setup:** A fresh WebSocket + TLS handshake to the Nomad HTTP API, ACL token resolution, and `alloc-exec` capability validation (plus any extra job/alloc lookup round trips).
2. **Nomad server control-plane hops:** Streaming RPC is proxied through Nomad servers to the server holding the target Nomad client's yamux session, then forwarded to the client. Data-plane bytes compete directly with Raft consensus, the single-threaded leader plan applier, client heartbeats, and blocking queries—creating a correctness risk (missed heartbeats → allocations marked lost) under concurrency.
3. **Host runtime & guest spawn overhead:** Nomad client → task driver → containerd → `containerd-shim-kata-v2` (`runtime-rs`) → ttrpc over vsock to `kata-agent` → OCI process spec construction, namespace/cgroup join, and `sh -c ...` spawn inside the guest.
4. **Return framing overhead:** Stdout/stderr travel back as JSON frames with base64-encoded payloads (~33% wire bloat, per-hop CPU overhead, small frames, weak backpressure).
5. **Agent fan-out amplification:** Pi's `edit` performs read + write (multiple execs); a coding turn with 25–40 tool calls executes this entire chain 40–60 times.

### 2.2 Separating Warm Calls from Cold Starts (Phase 0 Instrumentation)
Before cutting over, instrument warm calls and cold starts independently to establish a clean baseline:
- **Warm-call spans (same ready allocation):** Benchmark a no-op command, a representative file read, and a large-output command. Record connection setup, time to first byte (TTFB), total completion time, bytes transferred, exec count per Pi tool invocation, and whether the client hit a Nomad server vs. direct client.
- **Cold-start spans (first coding tool in a conversation):** Separately measure job submit → evaluation/placement, placement → driver start, image pull, Kata/Dragonball guest boot, CNI/egress setup, workspace hydration, and tool readiness.

---

## 3. Target Architecture

```text
 Platform ASG (Trusted)                          Sandbox ASG
┌────────────────────────────────────┐          ┌────────────────────────────────────────────────┐
│ Orchestrator Replicas (Node + Pi)  │          │ sandbox-gateway (Nomad system job, trusted)    │
│  • Pi SDK loop + LLM API keys      │  mTLS    │  • Registered in Consul (host service ONLY)    │
│  • Conversation state              │  gRPC    │  • Enforces Consul Intention + binding JWT     │
│  • MCP Gateway & credentials       │─────────▶│  • Enforces output caps, timeouts, audit logs  │
│  • Pooled HTTP/2 client per node   │  HTTP/2  │         │                                      │
│    (Consul Transparent Proxy,      │          │         │ Host-local TCP (< 1024)              │
│     DialedDirectly = true)         │          │         │ • nftables: only sandbox-gw UID      │
│                                    │          │         │ • TLS client-cert verified by guest  │
│ Postgres (Source of Truth):        │          │         ▼                                      │
│  conversation → {alloc,node,ip,gen}│          │ ┌── Kata 4.3.1 / Dragonball VM (Untrusted) ──┐ │
│                                    │          │ │ sandboxd (PID 1, static Go/Rust binary)    │ │
│ Pool Controller (Leader-elected):  │          │ │  • Native FS/ripgrep ops + bash subprocess │ │
│  • Nomad API for lifecycle ONLY    │          │ │  • Bounded call_id result ring buffer      │ │
│  • Event stream (topic=Allocation) │          │ │  • ZERO secrets/tokens/Consul identity     │ │
└────────────────────────────────────┘          │ └─────────────────────┬──────────────────────┘ │
                                                │                       │ tap/veth (anti-spoof)  │
                                                │                       ▼                        │
                                                │             Host nftables (default-deny)       │
                                                │                       │ TPROXY/REDIRECT 80/443 │
                                                │                       ▼                        │
                                                │           System MITM Egress Proxy             │
                                                │        + Host-Local Allowlist DNS (port 53)    │
                                                └────────────────────────────────────────────────┘
```

### Component Responsibilities & Trust Boundaries

| Component | Tier | Trust Level | Responsibilities |
|---|---|---|---|
| **Orchestrator (Pi SDK + Node)** | Platform ASG | Trusted | Runs agent loop, holds LLM keys & MCP gateway credentials, drives conversation state, holds single-replica conversation lease, computes `edit` diffs, signs short-lived binding tokens. |
| **Postgres** | Platform / Data | Trusted | Source of truth for `conversation → sandbox` bindings (`alloc_id`, `node`, `guest_ip`, `lease_generation`, `state`, `cohort_id`), warm-pool claims, and pre-dispatch `call_id` records. |
| **Pool Controller** | Platform ASG | Trusted | Watches Nomad Allocation event stream; maintains clean warm pool per shape/AZ; triggers `alloc stop` / job stop on release, TTL expiry, and node drain; reconciles orphans. |
| **`sandbox-gateway`** | Sandbox ASG (`system` job) | Trusted (Host) | Runs in trusted host/network namespace; verifies Consul Intentions + binding JWT + monotonic lease generation; proxies gRPC to local `sandboxd`; enforces byte/time caps; pushes per-IP policy updates to egress proxy at bind/unbind time. |
| **`sandboxd`** | Inside Kata VM (PID 1) | **Untrusted** | Static Go/Rust binary baked into sandbox image; reaps zombies; executes FS/search primitives in-process and `bash` as fresh subprocesses; verifies gateway TLS client cert against baked-in public CA; maintains bounded `call_id` ring buffer. |
| **System Egress Proxy + Local DNS** | Sandbox ASG (`system` job) | Trusted (Host) | Enforces per-sandbox domain allowlist via SNI/`Host` re-resolution, blocks DNS tunneling, injects scoped JIT credentials, holds MITM root CA private key outside all guests. |

### Why Pi and MCP Stay on the Platform ASG
- **Preserves lazy VM provisioning:** Pure-chat messages and non-coding MCP tool calls never touch the Sandbox ASG.
- **Zero secret exposure to untrusted code:** LLM API keys, OAuth/API tokens for MCP servers, and multi-tenant user records never cross into the Kata guest.
- **Simpler state & failover:** Conversation history, streaming UI connections, and tool-loop leases remain centralized on the Platform ASG. (If a workspace-dependent MCP operation needs files from the VM, it invokes the same `SandboxClient` binding.)

---

## 4. Data Plane Design

### 4.1 Cross-ASG Transport & Multi-Replica Routing

#### Primary Design: Direct Forward mTLS via Consul Transparent Proxy
- Register **`sandbox-gateway`** (the trusted Nomad `system` job on each sandbox node) in Consul with `DialedDirectly = true` in its `service-defaults` config entry (requires Consul transparent proxy / Nomad 1.8+).
- Each Platform ASG orchestrator replica runs a standard Consul Connect Envoy sidecar and maintains a small pool of long-lived multiplexed HTTP/2 gRPC connections—at most one connection per sandbox node (`O(sandbox_nodes)`).
- When any Pi replica needs to execute a tool for `conversation_id`, it resolves `{node_addr, alloc_id, guest_ip, lease_generation}` from Postgres (cached locally with invalidation on generation mismatch) and dials that specific sandbox node's `IP:port` directly. The Envoy sidecar transparently handles mTLS, leaf-certificate rotation, and Consul Intention enforcement without any custom TLS code in Node.js and without adding a stateful intermediate router tier.

```hcl
# Consul service-defaults config entry for sandbox-gateway
Kind = "service-defaults"
Name = "sandbox-gateway"
Protocol = "grpc"

TransparentProxy {
  DialedDirectly = true
}
```

#### Closing the Shared-SPIFFE Node-Identity Gap
Because every `sandbox-gateway` instance shares the same Consul service SPIFFE identity, mTLS proves *service membership* across the sandbox fleet, not *which specific node* answered. To prevent misrouting or stale-replica races:
1. **Single active loop per conversation:** Exactly one orchestrator replica drives a conversation under a lease with a monotonic `lease_generation` (epoch).
2. **Signed per-binding capability JWT:** The control plane issues a short-lived signed JWT containing `{alloc_id, node_id, conversation_id, lease_generation, exp}`.
3. **Gateway verification:** `sandbox-gateway` verifies the JWT signature, confirms `node_id == self`, confirms `alloc_id` is actively bound on this host, and confirms `lease_generation >= highest_seen` (fencing stale replicas without querying Postgres on the hot path).

#### Fallback Transports (If `DialedDirectly` Is Unavailable on Deployed Nomad/Consul Versions)
1. **Thin Go Connect-native local proxy sidecar** co-located with the Node.js orchestrator (keeps direct forward routing while avoiding hand-rolled Connect-native TLS/SPIFFE rotation in Node.js).
2. **Reverse-stream `sandbox-relay → sandbox-router`:** Each sandbox node's relay opens a persistent outbound bidirectional gRPC stream via standard Consul Connect Envoy sidecars to a replicated `sandbox-router` service on the Platform ASG, using an independently verified node-scoped credential (not just shared service identity) so a relay cannot claim arbitrary allocations.

---

### 4.2 Host Gateway ↔ Kata Guest Transport

**Primary Choice for v1: Host-Local TCP to the Allocation's Private CNI IP**

While Kata 4.3.1 Dragonball exposes a hybrid vsock Unix domain socket per VM, the council converged on **host-local TCP** for v1 because:
- Giving `sandbox-gateway`—a host process that parses untrusted guest responses—filesystem access to `/run/kata/` and containerd sockets expands the host privilege surface.
- Raw access to a hybrid vsock UDS supporting arbitrary `CONNECT <port>` also exposes guest management listeners (such as `kata-agent`).
- Coupling to Kata/containerd internal socket layouts creates upgrade fragility.

*(Hybrid vsock remains a clean future option specifically for airgapped/no-network VMs, ideally behind a narrowly privileged broker that maps `alloc_id → sandboxd_port` only.)*

#### Three Mandatory Hardenings for Host-Local TCP
1. **Host `nftables` UID lock & teardown fencing:** Allow only the dedicated `sandbox-gateway` UID (`meta skuid sandbox-gw`) to initiate TCP connections to `guest_ip:<control_port>`. Fence each connection to its allocation incarnation and forcibly close/invalidate cached connections on allocation teardown *before* CNI IP reuse.
2. **Privileged port binding (`< 1024`):** `sandboxd` binds a privileged port (e.g., `TCP 944` or `844`) as PID 1 before spawning unprivileged tool processes (`uid=1000`, `NoNewPrivs`). If `sandboxd` ever crashes, unprivileged user code cannot hijack the listener.
3. **Mandatory gateway TLS client-cert authentication (zero long-lived guest secrets):**
   - Bake only the **public CA certificate** for `sandbox-gateway` client certs into the read-only sandbox image.
   - `sandboxd` generates an ephemeral self-signed TLS keypair in memory on boot (providing transport encryption without baking any long-lived secret into the VM) and **requires** a valid `sandbox-gateway` client certificate on every connection.
   - Untrusted processes inside the guest cannot connect to `sandboxd` over localhost or the guest IP because they do not possess the gateway's client private key.
   - *(Note: Be explicit in security reviews that this is client-authenticated TLS, not symmetric mutual-identity mTLS—the gateway authenticates the VM via host-enforced CNI IP + per-tap anti-spoofing + allocation incarnation fencing.)*

---

### 4.3 `sandboxd` Protocol & Pi SDK Integration

Replace the execution backend behind Pi's coding tools with a `SandboxClient` speaking gRPC over the pooled HTTP/2 channel.

#### Recommended RPC Surface
| RPC | Execution Model in `sandboxd` | Notes |
|---|---|---|
| `ReadFile(path, offset, limit)` | In-process file I/O | Confined to workspace root (reject symlink/path escapes); returns `sha256` content hash for CAS edits. |
| `WriteFile(path, bytes, if_match_sha256)` | In-process write + atomic rename | Verifies `if_match_sha256` before atomic `rename()` inside workspace. Serializes cooperating writes. |
| `Stat` / `ReadDir` / `Glob` | In-process syscalls | Sub-millisecond; zero shell fork. |
| `Grep(pattern, path, flags)` | In-guest `ripgrep` (`rg`) or native search | Bounded result count & byte cap; respects `.gitignore`. |
| `Exec(call_id, cmd, cwd, env, timeout)` | Fresh `bash -c` subprocess in dedicated process group | Streams separate `stdout`/`stderr` chunks with flow control; cancellation sends `SIGTERM` → `SIGKILL` to the entire process group (`-pgid`). |
| `StartJob` / `AttachJob` / `Signal` | Managed background process handle | Explicit lifecycle for dev servers, watchers, or long builds without corrupting synchronous `bash` calls. |
| `Bind(workspace_spec, env)` | One-time initialization | Hydrates workspace (git clone through egress proxy or object-store snapshot restore) and marks VM ready. |
| `Ping()` | Liveness check | Used by `sandbox-gateway` / pool controller to confirm a freshly booted warm VM is ready before accepting claims. |

#### Key Design Rules
- **Keep `edit` logic in Pi on the orchestrator:** `ReadFile` → apply Pi's exact diff/patch logic → `WriteFile(if_match=sha256)`. This guarantees 100% parity with upstream Pi behavior. *Caveat:* `if_match` provides optimistic concurrency among cooperating tool writes, not against an arbitrary background `bash` command racing between hash check and rename.
- **Stateless `bash` per call:** Do not use a persistent interactive shell with stdout sentinel parsing—it is brittle, leaks environment/cwd state, and breaks on malformed output or nested shells. Fresh process spawn inside an already-booted Kata VM costs ~1–2 ms.
- **Double-enforce limits:** `sandboxd` truncates outputs (head/tail byte & line caps) and enforces timeouts, and **`sandbox-gateway` + orchestrator re-enforce those same caps and timeouts**. Never trust guest-reported framing, byte lengths, or exit codes for any security or billing decision.

---

### 4.4 Idempotency, Disconnects, and Failure Semantics

Combine **bounded guest-side reattachment** with **explicit indeterminate reporting** on the platform:

1. **Pre-dispatch persistence:** Before dispatching a mutating tool call (`Exec`, `WriteFile`), the orchestrator generates a random 128-bit `call_id` and persists `(conversation_id, lease_generation, call_id, request_digest, status='in_flight')`.
2. **Guest-side reservation & bounded ring buffer:**
   - On receiving `call_id`, `sandboxd` atomically reserves `(lease_generation, call_id, request_digest)` *before* starting execution.
   - Duplicate dispatches with the same key coalesce onto the running stream or replay the buffered result; digest mismatches are rejected.
   - Completed results are retained in a bounded ring buffer capped by **both total memory (e.g., 16 MiB, spilling large payloads to a quota'd tmpfs) and completion-relative TTL (e.g., 10 minutes)**—evicting by size first, then age. Running entries are never evicted until completion.
   - `sandbox-gateway` tracks issued `call_id`s and rejects any reattach/result for an ID it never dispatched (preventing result pre-planting by a compromised guest).
3. **Explicit `indeterminate` on uncertainty:**
   - If a network blip occurs, the orchestrator queries by `call_id` to reattach/reconcile.
   - If the entry was evicted, `sandboxd` restarted, or the VM/node was lost, the orchestrator **does not auto-replay** writes or shell commands (avoiding double `rm -rf`, duplicate `git push`, etc.). It surfaces an explicit `indeterminate` tool error to the LLM so the model can inspect state safely.
   - Automatic retry is permitted **only** for strictly read-only, idempotent calls (`ReadFile`, `Stat`, `ReadDir`, `Glob`, `Grep`).

---

## 5. Networking, Consul, and Security Hardening

**Threat Model:** Assume an attacker achieves **root inside the Kata guest VM** (with their own guest kernel). Kata isolates the guest from the host kernel; host-level networking and IAM/ACL boundaries must isolate the guest from the rest of your infrastructure.

### 5.1 Nomad Isolation
- **Dedicated node pools:** Partition nodes into `platform` and `sandbox` node pools so workloads cannot cross-schedule.
- **Dedicated namespace:** Run sandboxes in a `sandboxes` Nomad namespace.
- **Least-privilege orchestrator ACL:** Grant `submit-job`, `read-job`, and `alloc-lifecycle` on `sandboxes` only. **Remove `alloc-exec`** once migration is verified.
- **Zero ambient identity in sandbox job specs:** Every sandbox job MUST omit:
  - `service` and `connect` blocks
  - `vault` and `consul` blocks
  - `template` blocks reading Vault/Consul
  - Nomad workload identity (`identity { file = false, env = false }`)
  - Nomad Task API socket access  
  *(Kata shares alloc/secrets directories into the guest via virtio-fs; anything rendered there is immediately accessible to guest root.)*

### 5.2 Consul & Intentions
- **Mesh members:** Only trusted services (`orchestrator`, `mcp-gateway`, `pool-controller`, `sandbox-gateway`, and optionally `egress-proxy-policy`) participate in Consul Connect.
- **Sandbox-node Consul agent hardening:** Scope agent ACL token strictly to `node "<self>" write` and `service "sandbox-gateway" / "egress-proxy" write`. Bind Consul HTTP API to loopback/UDS only with `verify_incoming = true`.
- **Default-deny Consul Intentions:**

| Source Service | Destination Service | Action | Purpose |
|---|---|---|---|
| `*` | `*` | **Deny** | Default-deny baseline |
| `orchestrator` | `sandbox-gateway` | **Allow** | Direct forward tool RPCs |
| `pool-controller` | `sandbox-gateway` | **Allow** | Warm-pool health probes, bind/unbind, egress policy push |
| `orchestrator` | `mcp-gateway` | **Allow** | External MCP tool execution |
| `sandbox-gateway` | `*` | **Deny** | Compromised gateway cannot pivot back into platform services |

### 5.3 Host `nftables` & AWS Security Groups (Sandbox ASG)
Security Groups enforce boundaries at the EC2 host level, not per microVM. **Host `nftables` on sandbox nodes is the mandatory per-VM containment layer:**
- **Security Groups:**
  - Platform SG → Sandbox SG: allow **only** the `sandbox-gateway` mesh port.
  - Sandbox SG → Platform SG: **none** (except standard Nomad/Consul agent traffic to Nomad/Consul servers).
- **Host `nftables` rules on sandbox bridge/tap interfaces:**
  - **Default-deny** all forwarded traffic from the sandbox subnet.
  - **Per-tap/veth anti-spoofing:** Accept only packets matching the allocation's exact `ip saddr == <alloc_ip>` and assigned MAC address (prevents guest root from spoofing another tenant's IP to steal their egress credentials).
  - **Allow ONLY:**
    - `TCP 80, 443` (and any explicitly supported egress ports) transparently redirected (`TPROXY` / `REDIRECT`) to the local system egress proxy.
    - `UDP/TCP 53` to a host-local allowlist-only DNS resolver.
    - Inbound `TCP <sandboxd_port>` initiated strictly by `meta skuid sandbox-gw` (plus established/related return packets).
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

## 6. Cold-Start Mitigation, Warm Pools, and Kata 4.3.1 Tuning

### 6.1 Warm Pool Design in Nomad (Avoiding the Shared-Count `service` Job Trap)
> **Critical Pitfall:** Do **not** run a single Nomad `service` job with `count = N` where idle warm VMs and actively-bound user conversations share the same task group. When you scale `count` down or roll out a new sandbox image, Nomad's scheduler selects *arbitrary* allocations to stop/replace and will kill live coding sessions.

Choose one of two safe Nomad-native patterns based on your conversation creation rate:

#### Option A: Parameterized `batch` Job per VM (Recommended Default for Low–Moderate Churn)
- Define a parameterized `batch` job template per sandbox shape (CPU/RAM/image) with `restart { attempts = 0 }` and `reschedule { attempts = 0 }` (a dead VM is a dead sandbox—never auto-resurrect it).
- The pool controller dispatches clean VMs via `nomad job dispatch` to keep `K` idle warm VMs ready per shape/AZ.
- **Scale-down:** Stop *only* idle (unclaimed) dispatched jobs.
- **Image rollout:** Update the parameterized job template; new dispatches immediately use the new image while bound VMs run to completion naturally.
- **Release:** Stop the dispatched job on conversation release/TTL; tune Nomad `job_gc_threshold` for timely garbage collection.
- **Trade-off:** 1 Raft-backed dispatch job per coding conversation (orders of magnitude less load than per-tool `nomad exec`).

#### Option B: Fixed-Size, Versioned Cohorts of `service` Jobs (For High Churn / Minimal Raft Job Pressure)
- Run small, fixed-size `service` jobs keyed by shape, image digest, and cohort ID (e.g., `sandbox-pool-std-v42-c01`, `count = 10`).
- **Normal claim/release:** Claim clean allocs transactionally in Postgres; on release, fence the lease and call `nomad alloc stop <alloc_id>` (Nomad automatically places a clean replacement with zero job-register/GC churn). Admit the replacement into the claimable pool only after `sandbox-gateway` confirms a fresh VM + healthy `sandboxd`.
- **Safe scale-down or image rollout:** Atomically mark a cohort `draining` in Postgres (serialized with claims on the same cohort row), allow active leases in that cohort to finish, then stop the entire cohort job once empty. For rollouts, warm the new image cohort first before draining the old cohort.
- **Trade-off:** Slightly more controller logic and temporary spare capacity during drains, in exchange for near-zero Nomad job/GC churn at high scale.

### 6.2 One-Way Bind Flow & Sandbox Lifecycle
1. **Boot state:** Every warm VM starts with empty ephemeral storage, healthy `sandboxd`, and **deny-all** egress policy.
2. **Atomic claim & bind (on first coding tool call):**
   - Orchestrator atomically claims an idle VM in Postgres (`conversation_id`, `lease_generation = 1`). Concurrent first calls for the same conversation converge on the same binding.
   - `sandbox-gateway` pushes the conversation's egress allowlist + credential profile for `(alloc_ip, lease_generation)` to the local egress proxy.
   - `sandbox-gateway` calls `sandboxd.Bind(...)` to hydrate `/workspace` (e.g., git clone through the proxy or snapshot restore from object storage).
   - Mark binding `ready`. If any step fails, revoke proxy policy and destroy the allocation.
   - *Latency hiding:* Optionally trigger speculative claiming as soon as the LLM's streamed response begins emitting a coding tool name.
3. **Idle TTL & hard max lifetime:**
   - **Idle TTL (~30 minutes without tool calls):** Fence new calls, snapshot `/workspace` (e.g., `zstd` tarball or git bundle + dirty diff) to object storage through `sandbox-gateway`, revoke proxy policy, and destroy the VM. On resume, claim a fresh warm VM and restore `/workspace`.
   - **Hard max lifetime (8–24 hours):** Unconditional teardown and workspace snapshot to bound blast radius and prevent host drift.
   - **Never reuse a VM across conversations.** Unbinding always means destroying the VM and its ephemeral storage.
   - **Planned node drain / ASG termination:** Close affected nodes/cohorts to new claims, emit a gateway draining signal so orchestrators finish or snapshot active sessions before the drain deadline.
   - **Two-way reaper:** Periodically reconcile Postgres records against Nomad allocations to clean up both orphaned VMs and dangling DB rows.

### 6.3 Kata Containers 4.3.1 (`runtime-rs` + Dragonball VMM) Specifics
- **Bake sandbox images into the Sandbox AMI:** Image pulls are often the largest cold-start term. Prefer one pre-baked devbox image per hardware shape over many bespoke images.
- **Benchmark `/workspace` I/O explicitly:** Dragonball runs `virtio-fs` inline (no separate `virtiofsd`), which works well for read-only toolchain layers, but metadata-heavy coding workloads (`npm ci`, `cargo check`, `git status`) can still drag on `virtio-fs`. Benchmark `npm ci` and `git status` on your real repos comparing `virtio-fs` vs. a **guest block-mounted ext4 `/workspace`** (e.g., ephemeral `virtio-blk` / devmapper / blockfile). Note that a block-backed container image snapshotter alone does not cover a bind-mounted workspace.
- **Account for VMM + guest kernel memory overhead in Nomad:** Nomad task `resources.memory` tracks the container allocation, not the Dragonball VMM, guest kernel, or `kata-agent`. Measure host-side RSS at peak sandbox concurrency and either pad task memory or raise Nomad client `reserved.memory` to prevent host OOM kills. Skip Dragonball CPU/memory hotplug for now since Nomad does not dynamically account for it.
- **Dragonball VM Templating (`hypervisor.dragonball.factory.enable_template`):**
  - Kata 4.3.1's `runtime-rs` Dragonball backend implements snapshot restore on `x86_64` (`configuration-dragonball.toml.in`, default `false`, initialized via `kata-ctl factory init`).
  - **Keep it OFF by default.** The warm pool already removes boot time from the user request path. Only benchmark templating later if warm-pool refill latency causes pool misses during traffic bursts.
  - **Mandatory validation before enabling for multi-tenant untrusted code:**
    1. Confirm restore actually occurred (`runtime-rs` silently falls back to cold boot on template configuration mismatch).
    2. Prove guest RNG and ASLR reseed cleanly per clone (`vmgenid` / `virtio-rng` + early boot reseed) so clones do not share identical entropy/memory layouts.
    3. Evaluate copy-on-write shared template memory pages against your multi-tenant side-channel risk tolerance.
    4. Verify unique network interface identity and clean workspace mount initialization after restore.

---

## 7. Phased Rollout Plan & Verification Gates

| Phase | Scope | Exit Criteria / Verification Gates |
|---|---|---|
| **Phase 0: Measure** | Add tracing spans to existing `nomad exec` path (warm vs. cold) and Nomad server load metrics. | Baseline p50/p95/p99 for warm no-op, read, large-output `bash`, cold start breakdown, and execs per Pi turn. |
| **Phase 1: Data Plane** | Build `sandboxd` (PID 1), `sandbox-gateway` (`system` job), Consul `DialedDirectly` (or fallback), binding JWT auth, and host-local TCP with gateway client-cert verification. Cut over `read`/`write`/`edit`/`ls`/`find`/`grep` first, then `bash` with `call_id` ring buffer + `indeterminate` handling. Keep `nomad exec` behind a feature flag. | Canary on 1 sandbox node; output/truncation/exit-code parity tests pass; cancellation kills full process group; disconnect/reattach + stale-generation rejection + `indeterminate` non-replay tests pass; single-digit ms file ops confirmed. |
| **Phase 2: Hardening** | Deploy host `nftables` default-deny + per-tap anti-spoofing + IMDS/QUIC/VPC drops; enable SNI==Host + allowlist DNS on egress proxy; strip all Consul/Vault/workload-identity blocks from sandbox specs; revoke orchestrator `alloc-exec`. | Red-team exercise from **guest root**: verify inability to spoof neighbor IP, reach IMDS/VPC/Consul/Nomad, dial `sandboxd` from inside guest, bypass MITM via raw IP/QUIC/DNS tunneling, or read CA private key. |
| **Phase 3: Warm Pool & Lifecycle** | Deploy pool controller (Option A parameterized `batch` or Option B versioned `service` cohorts), bind-time egress policy push, speculative claiming, idle workspace snapshot/restore, and two-way reaper. Retire job-per-conversation. | Zero live sessions dropped during scale-down, image rollout, and planned node drain; pool hit rate & time-to-ready-workspace tracked; zero VM reuse verified. |
| **Phase 4: Kata 4.3.1 Tuning** | Bake images into Sandbox AMI; benchmark `virtio-fs` vs. block-mounted `/workspace`; tune Nomad memory overhead reservations; add `StartJob`/`AttachJob` for background dev servers; optionally evaluate Dragonball `enable_template`. | Measurable improvement on `npm ci` / `git status`; zero host OOMs at target sandbox density. |

---

## 8. Council Convergence Log

For future architectural reviews, here is how the three council perspectives resolved key tensions across two rounds:
- **Direct forward mTLS vs. reverse-stream `sandbox-router`:** Astra 6.2 initially favored reverse-initiated Envoy streams (`sandbox-relay → sandbox-router`), while Opus 5.5 proposed direct Connect-native mTLS in Node.js. In Round 2, Astra conceded the extra stateful router tier in favor of direct forward mTLS, Opus conceded hand-rolling TLS in Node.js in favor of Consul Transparent Proxy (`DialedDirectly = true`), and Astra highlighted the need for node pinning + binding-token checks since shared SPIFFE IDs prove service membership rather than node identity.
- **Hybrid vsock vs. host-local TCP:** Opus 5.5 initially favored Dragonball hybrid vsock, but conceded in Round 2 to 4 Neon and Astra 6.2's privilege-surface critique (avoiding `/run/kata/` + containerd socket exposure and raw `CONNECT <port>` access to `kata-agent`), tightening host-local TCP with `meta skuid`, privileged port `< 1024`, and mandatory gateway client-cert verification.
- **Warm pool mechanics:** 4 Neon identified that Opus 5.5's single shared-count `service` job would terminate live conversations during scale-down or image rollouts; Opus pivoted to parameterized `batch` dispatches while Astra proposed versioned draining `service` cohorts—both are documented above as the two clean Nomad options.
- **Dragonball templating & failure semantics:** Astra verified `factory.enable_template` directly in Kata 4.3.1's `runtime-rs` source (`x86_64`), converging with Opus's security validation gates (RNG/ASLR reseeding, CoW side channels, warm pool first). All three converged on layering `sandboxd`'s bounded `call_id` ring buffer with explicit `indeterminate` reporting on uncertainty.
