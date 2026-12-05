# Architecture Design History & Evolution

This document records **where we started**, the architectural options evaluated across a 3-model council (**Gemini 4 Neon**, **Claude Opus 5.5**, and **GPT-6.2 Astra**), how a competing **Reverse-Connect Sandbox Broker** proposal stress-tested our design, and the concrete bugs and simplifications that led to the final architecture in [`sandbox-execution-architecture.md`](./sandbox-execution-architecture.md).

---

## 1. Where We Started (Baseline Platform)

- **Platform ASG (Node.js / TypeScript):** Chat UI backed by the Pi SDK running directly in Node.js, connected to an MCP gateway serving many MCP servers. Messages that don't invoke coding tools finish directly in the agent loop without touching the sandbox tier.
- **Sandbox ASG (Nomad + Kata 4.3.1):** On the first coding tool call, the orchestrator uses the Nomad API to spin up a per-conversation sandbox job running Kata Containers 4.3.1 (`runtime-rs` + Dragonball VMM). All guest egress routes through a system-level MITM egress proxy with a trusted self-signed root CA for domain allowlisting and credential injection.
- **Cluster networking:** Nomad + Consul with Consul Intentions across separate Platform and Sandbox ASGs.
- **The pain:** Every coding tool call executed via **`nomad exec`**, traversing the Nomad control plane (fresh WebSocket/TLS, server proxying alongside Raft/heartbeats, Nomad client → task driver → `containerd-shim-kata-v2` → `kata-agent` ttrpc/vsock → fresh shell spawn → base64 JSON frames). A single agent turn with 25–40 coding calls incurred hundreds of milliseconds to seconds of overhead per call, on top of cold-start VM scheduling/boot latency.

---

## 2. Stage 1 — Council Round 1 (Independent Proposals)

All three models independently analyzed the problem before seeing each other's designs.

### Immediate Unanimous Convergence
- **Keep Pi's loop, LLM keys, conversation state, and the MCP gateway on the Platform ASG.** Do not move Pi inside the VM (preserves lazy sandbox creation and keeps all secrets out of the guest).
- **Remove Nomad from the per-tool-call data plane** (placement/drain/teardown only).
- **Run a lightweight, untrusted `sandboxd` daemon inside each Kata VM** (native file/search ops + subprocess `bash`) behind a **trusted host-side per-node daemon** deployed as a Nomad `system` job on the Sandbox ASG.
- **Keep Kata VMs completely out of Consul** (zero catalog entries, zero Envoy sidecars inside VMs, zero Nomad/Consul/Vault tokens or workload identity in the guest).
- **Use a warm pool of clean, never-reused VMs** bound once per conversation and destroyed on release.

### Five Divergences Entering Round 2
1. **Cross-ASG connection direction:** Opus 5.5 & 4 Neon proposed direct forward mTLS (`orchestrator → sandbox-gateway`, with Opus suggesting Connect-native TLS in Node.js). Astra 6.2 proposed a reverse-initiated bidirectional stream (`sandbox-relay → sandbox-router`) over standard Consul Connect Envoy sidecars.
2. **Host gateway ↔ Kata guest transport:** Opus 5.5 preferred Dragonball **hybrid vsock** (`/run/kata/<sandbox-id>/...`); Astra 6.2 & 4 Neon preferred **host-local TCP** to the alloc's private CNI IP.
3. **Nomad warm pool mechanics:** Opus 5.5 proposed a single Nomad `service` job (`count = N`) recycled via `nomad alloc stop`. **4 Neon flagged an operational trap:** if idle and actively-bound VMs share one Nomad `service` job, scaling `count` down or rolling out a new image causes Nomad to kill *arbitrary* allocations—including live user coding sessions.
4. **Kata 4.3.1 Dragonball VM templating:** Opus 5.5 doubted templating applied to Dragonball; Astra 6.2 verified in Kata 4.3.1's `runtime-rs` source (`dragonball/inner.rs`, `virt_container/lib.rs`) that `hypervisor.dragonball.factory.enable_template` exists on `x86_64` (default `false`, silently falling back to cold boot on mismatch).
5. **Disconnect recovery:** Opus 5.5 emphasized a guest-side `call_id` result ring buffer; Astra 6.2 emphasized explicit `indeterminate` reporting and suppressing automatic replay of mutations.

---

## 3. Stage 2 — Council Round 2 (First Convergence → v1 Doc)

Cross-critique resolved all five fault lines into v1 of the architecture document:
- **Host-to-guest transport:** Opus 5.5 conceded hybrid vsock after the privilege-surface critique (giving a parser of untrusted guest data access to `/run/kata/` and containerd sockets, plus raw hvsock `CONNECT <port>` reaching `kata-agent`). Unanimous convergence on **host-local TCP (`< 1024`) + `meta skuid` host `nftables` + mandatory gateway TLS client-cert auth** (verified against a baked-in public CA, so zero long-lived secrets in the guest).
- **Cross-ASG transport (v1 attempt):** Astra 6.2 conceded the extra stateful `sandbox-router` tier in favor of direct forward mTLS; Opus 5.5 conceded hand-rolling TLS in Node.js and proposed Consul Transparent Proxy with `DialedDirectly = true`. *(Later caught as buggy in Stage 3!)*
- **Safe Nomad warm pools:** Both Opus 5.5 and Astra 6.2 conceded the shared-count `service` job trap, yielding two safe options: parameterized `batch` dispatches (Opus/4 Neon) and versioned draining `service` cohorts (Astra).
- **Kata 4.3.1 guidance:** Warm pool first; benchmark `virtio-fs` vs. block-mounted `/workspace` and pad Nomad memory reservations for VMM/kernel overhead; keep `enable_template` off by default pending RNG/ASLR reseeding and CoW side-channel validation.
- **Failure semantics:** Layer both—pre-dispatch `call_id` + bounded guest ring buffer for clean reattach, plus explicit `indeterminate` non-replay when evicted or lost.

---

## 4. Stage 3 — Stress-Test Against an External Proposal (Reverse-Connect Sandbox Broker)

We then compared our v1 doc side-by-side against an independent agent's **Reverse-Connect Sandbox Broker** proposal (which put a Consul Connect Envoy sidecar inside every sandbox allocation, injected a `{conversation_id, alloc_id}` JWT via Nomad task env, ran a persistent PTY shell, and reverse-connected directly to a Redis-backed `sandbox-broker`).

Reconvening the council to steelman and critique both plans produced two crucial outcomes:

### A. Why the Reverse-Connect-from-VM Proposal Was Rejected
1. **Putting Consul Connect inside untrusted Kata VMs breaks the isolation model:** Nomad Connect relies on a shared allocation network namespace—a host-side Envoy isn't on the Kata guest's loopback, and running Envoy inside the VM gives guest root the `agent-sandbox` leaf cert, Consul token, and an intentional egress-proxy bypass straight into the Platform ASG (plus Consul catalog churn and Envoy RAM/boot tax per VM).
2. **Submission-time env JWT is both leaky and impossible:** Any `bash` command can read task env vars, Nomad assigns `alloc_id` *after* submission, and warm-pool VMs boot *before* a `conversation_id` exists.
3. **Shared-count `service` job + persistent PTY + Redis TTL reconnects:** Re-introduces live-session eviction on scale-down/rollouts, fragile PTY sentinel parsing/merged stdio, and un-fenced/untracked in-flight mutations across broker rolling deploys.

### B. Three Genuine Bugs Found in *Our Own* v1 Design (and Fixed in v2!)
Comparing against a simpler design forced us to audit every layer of v1—and caught three real flaws:
1. **`DialedDirectly = true` broke our host-netns `meta skuid` lock (and Nomad routability):** `DialedDirectly` requires Consul Transparent Proxy on `sandbox-gateway`, forcing it into a bridge network namespace with Envoy. Nomad bridge alloc IPs aren't routable across hosts like Kubernetes pod IPs, and `nftables` `meta skuid sandbox-gw` only matches sockets originating in the **host network namespace**.
   - **v2 Fix:** Drop `DialedDirectly` and Envoy transparent proxy on this hop. Run `sandbox-gateway` on **host networking** as a Go service terminating Consul-issued mTLS directly (`caLeaf`/`caRoots` rendered & auto-rotated by Nomad `template` blocks, checking Consul Intentions via the local Consul authorize API). Node.js hot-reloads its own Nomad-rendered `caLeaf`/`caRoots` into `tls.SecureContext` (~40 lines). Now host IPs are routable, zero Envoy transparent proxy is needed, and `meta skuid` works cleanly.
2. **Lease-fencing race in `generation >= highest_seen`:** After a lease transfers from `gen=1` to `gen=2`, the old holder (`gen=1`) could still pass `1 >= 1` until the gateway learned of `gen=2`, and a gateway restart wiped `highest_seen`.
   - **v2 Fix:** Install and acknowledge `active_generation = N` at `sandbox-gateway` *before* activating the new lease holder, enforce **strict equality (`generation == active_generation`)**, and refuse calls for unknown allocations after a gateway restart until revalidated against Postgres.
3. **Docker `DOCKER-USER` ordering & rollout sequence:** If Kata runs via Nomad's Docker driver rather than `containerd`, Docker owns host `iptables` chains and will fight standalone `nftables` rules unless placed in `DOCKER-USER`. Additionally, host network containment must ship **ahead of** the first untrusted canary (moved into Phase 1, not Phase 2).

### C. Simplifications Cut for v2
- **Trimmed warm pool to parameterized `batch` dispatches only** for v1 (defer versioned draining `service` cohorts until Raft metrics justify them).
- **Simplified `call_id` ring buffer** to a small in-memory cap only (dropped tmpfs spill; `indeterminate` is the real safety net).
- **Deferred** Dragonball `enable_template`, speculative claims, and background dev-server handles until measurements justify them.
- **Documented the exact firewall-constrained fallback (Option B):** Only if org policy forbids *any* Platform SG → Sandbox SG inbound port, keep the trusted **host-side** `sandbox-gateway` (still zero Consul/secrets in Kata VMs) and have *it* reverse-connect to a broker with node-scoped auth and epoch-fenced Redis ownership.

---

## 5. Summary: Before vs. Final Architecture

| Area | Starting Point | Final v2 Architecture |
|---|---|---|
| **Tool transport** | `nomad exec` (control-plane WebSocket + kata-agent spawn + base64 JSON per call) | Pooled HTTP/2 gRPC with Consul-rendered mTLS (`caLeaf`/`caRoots`) → host-network Go `sandbox-gateway` → host-local TCP (`< 1024`) → PID 1 `sandboxd` |
| **Consul / Mesh** | Potential pressure to register sandboxes in Consul | Kata VMs stay **100% outside Consul**; Consul CA + Intentions authorize only trusted host/platform services |
| **Security boundary** | MITM egress proxy | MITM egress proxy hardened (SNI==Host, allowlist DNS, pre-NAT IP attribution) + host `nftables`/`DOCKER-USER` default-deny, per-tap anti-spoofing, IMDS/QUIC/VPC drops, zero guest secrets, strict-equality lease fencing |
| **Cold starts** | On-demand Nomad job per conversation | Clean, never-reused warm pool via parameterized `batch` dispatches + AMI-baked images + `/workspace` I/O benchmarking |
| **Failure semantics** | Raw `nomad exec` failure | Pre-dispatch `call_id` + small in-memory ring buffer + explicit `indeterminate` non-replay on writes/shell |
