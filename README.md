# José Javier Sánchez Hidalgo

**Enterprise Infrastructure Architect & Systems Researcher**  
*Specializing in Hybrid/Multicloud Architecture, Low-Latency Systems, and Deterministic Security Boundaries for Autonomous AI Agents.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jjsh/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:josejavish@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/josejavish1)

---

### About Me

I design complex enterprise infrastructure architectures, hybrid/multicloud platforms, and deterministic execution boundaries for autonomous AI systems. 

My professional career spans enterprise solution architecture, data centers, platform engineering, and operational resilience. Alongside large-scale enterprise deployments, my systems research focuses on the foundational security challenges of autonomous agent execution: eliminating ambient authority, mitigating the Confused Deputy problem in autoregressive models, and enforcing wire-level Linux kernel containment.

---

### Featured Research & Open Source

#### 🛡️ [IntentLock](https://github.com/josejavish1/intentlock) — Deterministic Execution Boundary for Agent Tool Protocols
*Sub-millisecond (361 µs) unprivileged authorization broker in Rust mediating Model Context Protocol (MCP) tool execution.*

* **Core Principle:** *AI agents may be probabilistic. Security enforcement must be deterministic.*
* **Dual-Plane Architecture:**
  * **User-Space Cryptographic Authorization:** Ed25519 (RFC 8032) signature verification over RFC 8785 canonical JSON arguments (JCS) with atomic VFS nonce claiming (`open(O_CREAT | O_EXCL)`) for replay defense.
  * **In-Kernel Mandatory Confinement:** Unprivileged Linux sandboxing combining Landlock LSM ABI v3 (restricting filesystem mutations to isolated scratch/workspace hierarchies) and Seccomp-BPF (blocking network sockets, ptrace, and privileged syscalls).
* **Security Efficacy:** Evaluated against NeurIPS 2024 AgentDojo and AAAI 2026 MCPTox benchmarks (0.0% Attack Success Rate across evaluated attacks) while preserving 100.0% benign task completion with zero false rejections.
* **Formal Verification:** Abstract synchronization protocol modeled in TLA+ and verified with TLC (51,840 reachable states, 0 violations), complemented by Kani bounded model checking (CBMC) and Loom concurrency linearizability testing.

---

### Research & Engineering Focus Areas

* **Agentic Systems & Protocols:** Model Context Protocol (MCP), Agent Execution Boundaries, Autonomous Actuation Runtimes.
* **Operating Systems & Security:** Linux Kernel Sandboxing (Landlock LSM, Seccomp-BPF, Namespaces), Zero Trust Architecture, Reference Monitors.
* **Enterprise Architecture:** Hybrid Cloud, Multicloud, Data Centers, Platform Engineering, High-Availability Systems.
* **Systems Engineering:** Rust, Linux Systems Programming, TLA+, Formal Methods, Concurrency.

---

### Connect

* **LinkedIn:** [linkedin.com/in/jjsh](https://www.linkedin.com/in/jjsh/)
* **Email:** [josejavish@gmail.com](mailto:josejavish@gmail.com)
