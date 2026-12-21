<a href="https://kxwie-studios.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img alt="Lukas Seidl — Systems, Reverse Engineering & Applied AI" src="./assets/header-dark.svg" width="100%">
  </picture>
</a>

<p>
  <a href="https://kxwie-studios.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/PORTFOLIO-kxwie--studios.github.io-d96b43?style=flat-square&labelColor=141619"></a>
  <a href="mailto:lukas.seidl1304@icloud.com"><img alt="Email" src="https://img.shields.io/badge/CONTACT-lukas.seidl1304%40icloud.com-24272d?style=flat-square&labelColor=141619"></a>
  <img alt="Location" src="https://img.shields.io/badge/BASE-Salzburg%2C%20AT-24272d?style=flat-square&labelColor=141619">
</p>

Systems developer and reverse engineer based in Salzburg, Austria. Owner and maintainer of **Kiwi Tweaks** and **Kxwie Studios**, focused on JVM bytecode transformation, native Windows anti-tamper architecture, polymorphic virtual machines, and applied AI tooling.

### Selected Systems

| Project | Stack | Status | Overview |
| :--- | :--- | :--- | :--- |
| [**KxwieGuard**](https://github.com/Kxwie-Studios/kxwieguard) | Java 21+ · ASM 9 | [![CI](https://img.shields.io/github/actions/workflow/status/Kxwie-Studios/kxwieguard/ci.yml?branch=main&style=flat-square&label=CI&labelColor=141619&color=4ea87e)](https://github.com/Kxwie-Studios/kxwieguard/actions) [![Release](https://img.shields.io/github/v/release/Kxwie-Studios/kxwieguard?style=flat-square&label=&labelColor=141619&color=d96b43)](https://github.com/Kxwie-Studios/kxwieguard/releases) | 20-pass Java 21+ bytecode obfuscator with AES/XOR string encryption, opaque predicates, built-in `--verify` ASM checking, and ProGuard mapping export. |
| [**Kiwi VM**](https://github.com/Kxwie-Studios/kiwi-vm) | Rust · BLAKE3 · MBA | [![CI](https://img.shields.io/github/actions/workflow/status/Kxwie-Studios/kiwi-vm/ci.yml?branch=main&style=flat-square&label=CI&labelColor=141619&color=4ea87e)](https://github.com/Kxwie-Studios/kiwi-vm/actions) [![Release](https://img.shields.io/github/v/release/Kxwie-Studios/kiwi-vm?style=flat-square&label=&labelColor=141619&color=d96b43)](https://github.com/Kxwie-Studios/kiwi-vm/releases) | Indirect-threaded polymorphic bytecode VM with private build-secret codegen, modular-inverse MBA arithmetic, masked register operands, and silent cryptographic poison diffusion. |
| [**Kiwi Shield**](https://github.com/Kxwie-Studios/kiwi-shield) | Rust · Win32 · PE32+ | [![CI](https://img.shields.io/github/actions/workflow/status/Kxwie-Studios/kiwi-shield/ci.yml?branch=main&style=flat-square&label=CI&labelColor=141619&color=4ea87e)](https://github.com/Kxwie-Studios/kiwi-shield/actions) [![Release](https://img.shields.io/github/v/release/Kxwie-Studios/kiwi-shield?style=flat-square&label=&labelColor=141619&color=d96b43)](https://github.com/Kxwie-Studios/kiwi-shield/releases) | Windows runtime anti-tamper crate: zero-IAT PEB hash resolver, relocation-normalized PE `.text`/`.rdata` integrity, `#[kiwi_obf]` CFG flattener, TPM 2.0 DPoP, and VM-bound envelopes. |
| **Kiwi Tweaks** | Windows Internals | `Active` | Reversible low-latency Windows system optimization, power-plan, scheduler, and diagnostic tooling. |

### Engineering Focus

| Domain | Practice |
| :--- | :--- |
| **Reverse Engineering & Protection** | JVM bytecode & ASM 9 internals, PE32+ relocations & IAT/syscall verification, control-flow flattening, polymorphic VMs, non-linear MBA |
| **Systems & Tooling** | Rust, Java 21+, Win32/CNG/DPAPI/TPM 2.0, hardware fingerprinting, deterministic & verifiable release pipelines |
| **Applied AI Engineering** | Agent orchestration, LLM evaluation pipelines, context engineering, Python automation, local inference tooling |
| **Verification** | Automated bytecode verification (`CheckClassAdapter`), adversarial red-team test suites, multi-secret build-time polymorphism stress tests |

---

Portfolio: [kxwie-studios.github.io](https://kxwie-studios.github.io) · Direct contact: [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
