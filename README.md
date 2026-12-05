# nomad-kata-sandbox

Architecture and implementation workspace for fast, isolated coding-agent sandbox execution on **HashiCorp Nomad**, **Consul**, and **Kata Containers 4.3.1** (`runtime-rs` + Dragonball VMM)—replacing `nomad exec` with a low-latency, security-hardened data plane for Pi SDK agents.

## Documentation

- **Architecture Design (v2):** [`sandbox-execution-architecture.md`](./sandbox-execution-architecture.md) — Complete target design, security boundaries, warm-pool lifecycle, Kata 4.3.1 tuning, and phased rollout plan.
- **Design History & Evolution:** [`design-history.md`](./design-history.md) — Where we started (`nomad exec`), how the 3-model council converged across multiple rounds, what changed when stress-tested against a Reverse-Connect Broker alternative, and the bugs fixed along the way.

## Key Highlights
- **Trusted Platform ASG / Untrusted Sandbox ASG separation:** Pi SDK loop, LLM keys, conversation state, and the MCP gateway stay on the Platform ASG; only coding tool backends cross into the Kata microVM.
- **No Nomad on the hot path:** Nomad handles VM lifecycle only; tool calls run over pooled HTTP/2 gRPC with Consul-issued mTLS (`caLeaf`/`caRoots` rendered by Nomad templates) → host-network Go `sandbox-gateway` → host-local TCP (`< 1024`, `meta skuid` locked, gateway client-cert verified) → PID 1 `sandboxd`.
- **Zero Consul/Vault/Nomad identity inside VMs:** Kata guests stay completely outside the Consul service mesh, contained by host `nftables`/`DOCKER-USER` rules, per-tap anti-spoofing, and a hardened system-level MITM egress proxy.
- **Safe warm pool of clean, never-reused VMs:** Parameterized `batch` dispatches ensure scaling down or rolling out new sandbox images never evicts active user coding sessions.
