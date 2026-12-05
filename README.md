# nomad-kata-sandbox

Architecture and implementation workspace for fast, isolated coding-agent sandbox execution on **HashiCorp Nomad**, **Consul**, and **Kata Containers 4.3.1** (`runtime-rs` + Dragonball VMM)—replacing `nomad exec` with a low-latency, security-hardened data plane for Pi SDK agents.

## Design Document

Read the full architecture design in [`sandbox-execution-architecture.md`](./sandbox-execution-architecture.md).

### Key Highlights
- **Trusted Platform ASG / Untrusted Sandbox ASG separation:** Pi SDK loop, LLM keys, conversation state, and the MCP gateway stay on the Platform ASG; only coding tool backends cross into the Kata microVM.
- **No Nomad on the hot path:** Nomad handles VM lifecycle only; tool calls run over pooled HTTP/2 gRPC via Consul Transparent Proxy (`DialedDirectly = true`) → per-node trusted `sandbox-gateway` → host-local TCP → PID 1 `sandboxd`.
- **Zero Consul/Vault/Nomad identity inside VMs:** Kata guests stay completely outside the Consul service mesh, contained by host `nftables`, per-tap anti-spoofing, and a system-level MITM egress proxy.
- **Warm pool of clean, never-reused VMs:** Parameterized `batch` dispatches or versioned draining `service` cohorts for safe scale-down and zero-disruption image rollouts.
