# Agent Runtime and Sandbox

Navigation: [[Home]] | [[Architecture]] | [[Security and Trust Model]] | [[Developer Guide]]

## Overview
Frontier OS executes agents within a strictly isolated environment known as the **Frontier Sandbox**. This ensures that autonomous logic can be run securely without compromising the host system or other concurrent agent processes.

## Sandbox Architecture
The sandbox is built on top of `firecracker-vmm` or `gVisor` (depending on the node configuration), providing hardware-level isolation with minimal overhead.

### Key Isolation Layers
1. **Network Isolation**: By default, agents have no external internet access unless a `Bridge Service` is explicitly granted in the pipeline manifest.
2. **Resource Limits**: 
   - **CPU**: Quotas enforced via cgroups.
   - **Memory**: Hard limits (e.g., 256MB default).
   - **Storage**: Ephemeral read-write layer; persistent storage requires a `Mount` declaration.
3. **Syscall Filtering**: Restricted set of allowed syscalls to prevent escape vulnerabilities.

## Supported Runtimes
Agent.bay supports multiple language-specific runtimes:
- **python-3.11-sandbox**: Optimized for ML/AI workflows with pre-loaded scientific libraries.
- **nodejs-20-slim**: Ideal for fast, event-driven task dispatch.
- **rust-wasm**: High-performance, memory-safe execution via WebAssembly.

## The Agent Lifecycle
1. **Provisioning**: Sandbox image is pulled and initialized.
2. **Bootstrap**: Environment variables and pipeline inputs are injected.
3. **Execution**: The agent logic runs the `main()` function.
4. **Cleanup**: Ephemeral state is wiped; results are returned to the [[Task Dispatch Engine]].

## Runtime Manifest (example)
```yaml
runtime:
  type: "python-3.11"
  limits:
    cpus: 1
    memory: "512MB"
  capabilities:
    - "read-only-fs"
    - "bridge-bitrefill"
```

---

## Related Pages
- [[Architecture]] – High-level system design
- [[Security and Trust Model]] – How we ensure agent integrity
- [[Task Dispatch and Routing Logs]] – Managing the inputs/outputs of the sandbox
- [[Developer Guide]] – Best practices for sandbox-friendly code