<img alt="Jacob Metoyer — Founder & Chief Architect of Hamon Unbound LLC (HAMON 刃文)." src="./assets/profile-banner.webp" width="100%">

## Jacob Metoyer — Founder & Chief Architect, [HAMON 刃文](https://hamon.works)

**Long Beach, CA** · Physics & CS Researcher at CSULB (NIH BUILD Scholar) · **[hamon.works](https://hamon.works)** · **[LinkedIn](https://www.linkedin.com/in/jacobmetoyer/)** · **[X (@HamonUnbound)](https://x.com/HamonUnbound)** · **[YouTube](https://www.youtube.com/@HamonWorks)** · **[Hugging Face](https://huggingface.co/jpmetoyer)** · **[ORCID](https://orcid.org/0009-0004-7056-1791)** · **[jacob@hamon.works](mailto:jacob@hamon.works)**

**[HAMON 刃文](https://hamon.works)** *(Hamon Unbound LLC — "Hardness at the edge. Resilience in the spine.")* builds self-verifying multi-agent execution infrastructure, mechanized Lean 4 / TLA+ formal soundness gates (`3,225+` zero-`sorry` theorems across compilers, distributed consensus, and GPU kernels), deterministic capability sandboxes, and real-time continuum physics & 3D simulation—where executable verification gates and negative controls come before claims.

### Selected Open-Source Systems & Research

| Repository | Stack & Release | Architecture & Verification Scope |
| :--- | :--- | :--- |
| [**`casfs-cow`**](https://github.com/Jacob-Met/casfs-cow) | `Rust` · `FUSE3` · `C` · `v0.1.0` (`Apache-2.0`) | Content-addressed copy-on-write filesystem and sealed workspace snapshots: Prolly-tree directory indexing, FUSE3 overlays, bounded Merkle sync, and Reed–Solomon healing (`754.22 MiB/s` warm snapshot reads). |
| [**`wasmsand-rt`**](https://github.com/Jacob-Met/wasmsand-rt) | `Rust` · `WebAssembly` · `v0.1.0` (`Apache-2.0`) | Deterministic capability-scoped WebAssembly sandbox runtime in safe Rust (`#![forbid(unsafe_code)]`, `10` crates): fuel-metered default-deny WASI Preview 1 engine, `4 KiB` page-granular `O(dirty_pages)` CoW zygote reset, monotone capability VFS, and deterministic transcript replay. |
| [**`formal-compiler-wasm`**](https://github.com/Jacob-Met/formal-compiler-wasm) | `Rust` · `Lean 4` · `Wasm` · `v0.1.0` (`Apache-2.0`) | Mechanized compiler passes and WebAssembly verification: block-argument SSA compiler to `x86_64` and `AArch64` (`63` Rust crates) paired with `16` Lean 4 proof modules (`305` zero-`sorry` theorems), SMT translation validation, relocatable `ELF64` emission, and an in-tree `AArch64` emulator. |
| [**`CaptureSuite`**](https://github.com/Jacob-Met/CaptureSuite) | `Python` · `C++` · `PySide6` · `v0.1.6` (`GPL-3.0`) | Multimodal research capture platform: orchestration daemon, versioned worker plugins, Lab Streaming Layer (LSL) bridge, cryptographically sealed MCAP session packages with offline QC, and PySide6 operator UI. |
| [**`worldlaw`**](https://github.com/Jacob-Met/worldlaw) | `JavaScript` · `Python` · `C++` · `v0.2.1` (`MIT`) | Active-experimentation physical and causal law discovery from observations: fits competing executable dynamical models, designs discriminating experimental inputs under unknown initial states, and replays held-out prediction histories. |
| [**`nullgarden`**](https://github.com/Jacob-Met/nullgarden) | `Python` · `JavaScript` · `R` (`MIT`) | Executable negative controls and signal-ablation falsification harness for scientific ML: reruns classifiers under batch-preserving null controls and predeclared invariant checks to expose shortcut learning and batch confounding. |
| [**`canvaspilot`**](https://github.com/Jacob-Met/canvaspilot) | `Python` · `Playwright` · `MCP` (`MIT`) | MCP server and CLI for Canvas LMS workflows riding authenticated browser sessions via a stay-open Playwright SSO/MFA session broker over structured Canvas REST endpoints. |
| [**`TowerOps`**](https://github.com/Jacob-Met/TowerOps) | `Python` · `Agents` | Synthetic ATC conflict-awareness and bounded-agent research demo built with Strands Agents. |

### Live Interactive WebGL2 & Hybrid-AI Applications

| Repository | Live Demo | Summary |
| :--- | :--- | :--- |
| [**`viewportnano-hybrid-ai`**](https://github.com/Jacob-Met/viewportnano-hybrid-ai) | [**Launch**](https://hamon-viewportnano.web.app) | Offline-ready WebGL2 3D PBR/GLSL look-development studio with A/B split-wipe diffing. |
| [**`ashenecho-hybrid-ai`**](https://github.com/Jacob-Met/ashenecho-hybrid-ai) | [**Launch**](https://hamon-ashenecho.web.app) | WebGL2 rain-temple samurai duel & Swift iOS shell with a between-duel Nemesis Director. |
| [**`vaultbrief-hybrid-ai`**](https://github.com/Jacob-Met/vaultbrief-hybrid-ai) | [**Launch**](https://hamon-vaultbrief.web.app) | Local PII-shielded document review & Chrome MV3 Side Panel with byte-exact Wire Inspector. |
| [**`pulsesketch-hybrid-ai`**](https://github.com/Jacob-Met/pulsesketch-hybrid-ai) | [**Launch**](https://hamon-pulsesketch.web.app) | Offline 4-track polymetric Web Audio synthesizer & hybrid 5-section song workflow. |
| [**`fieldpulse-hybrid-ai`**](https://github.com/Jacob-Met/fieldpulse-hybrid-ai) | [**Launch**](https://hamon-fieldpulse.web.app) | Offline-first engineering inspection console & Capacitor Android/iOS field register. |

### [HAMON 刃文](https://hamon.works) — Six Frontier Divisions (`Hamon Unbound LLC`)

- **[Embodied & Cyberbrain](https://hamon.works/divisions/embodied-cyberbrain)** — Continual weight-space plasticity, real-time 3D/continuum simulation, and native Rust engine systems (`WebGPU · Vulkan · Metal · OpenXR`).
- **[Autonomous Defense](https://hamon.works/divisions/autonomous-defense)** — Air-gapped execution infrastructure, post-quantum mTLS federation, and deterministic formal safety verification.
- **[Orbital & Stellar](https://hamon.works/divisions/orbital-stellar)** — Orbital mechanics, coupled thermal/structural simulation, and fault-tolerant flight-software verification.
- **[Energy & Matter](https://hamon.works/divisions/energy-matter)** — Inverse hardware engineering, parametric B-Rep/SDF synthesis, and coupled multi-physics solvers.
- **[Programmable Biology](https://hamon.works/divisions/programmable-biology)** — Multimodal capture, causal discovery, and physical-plausibility falsification harnesses for life sciences.
- **[Silicon, Photonics & Quantum](https://hamon.works/divisions/silicon-photonics-quantum)** — Hardware-roofline CUDA (`sm_89`) compute, formal compiler passes, and low-level verification pipelines.

---

**[Start an Inquiry](https://hamon.works/inquire)** · **[hamon.works](https://hamon.works)** · **[LinkedIn](https://www.linkedin.com/in/jacobmetoyer/)** · **[X (@HamonUnbound)](https://x.com/HamonUnbound)** · **[YouTube](https://www.youtube.com/@HamonWorks)** · **[Hugging Face](https://huggingface.co/jpmetoyer)** · **[ORCID (0009-0004-7056-1791)](https://orcid.org/0009-0004-7056-1791)** · **[jacob@hamon.works](mailto:jacob@hamon.works)**
