### Lukas Seidl

Systems, reverse engineering, and applied AI developer in Salzburg, Austria. Creator and maintainer of [**KiwiTweaks**](https://kiwitweaks.net).

Building native Windows optimization & anti-tamper software, Java/JNI and Rust obfuscators, desktop PE32+ reverse-engineering tools, and deterministic LLM evaluation harnesses.

**Flagship Product**

- [**KiwiTweaks**](https://kiwitweaks.net) (`v2.5.0`) — Native Windows 10 & 11 optimization suite built with Rust, Tauri v2, React 19, Next.js 16 & Cloudflare Workers. Ships 358 hardware-filtered reversible tweaks, live AMI Aptio IV/V UEFI BIOS tuning, PCIe MSI-X & IRQ System Lab, 38 Auto Game-Launch profiles, Windows Update Drift Shield, and WAL SQLite + VSS transactional rollback — hardened in production with `kiwi-vm` and `kiwi-shield` ([`kiwitweaks-releases`](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open Source**

- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.3.0`) — Memory-safe Rust PE32+ reverse-engineering workstation & GUI with x86/x64/ARM64 EntryPoint disasm, clickable CFG SVG, .NET CLR metadata, live pattern search & YARA export
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v2.4.0`) — 22-pass Java 17+ bytecode obfuscator on ASM 9 with `ConstantDynamic` strings, bijective switches, MBA, Quilt/Fabric/NeoForge/Mixin guards & ProGuard stack-trace retracing
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v1.3.0`) — Java-to-Native (JNI) compiler for JDK 17+ with atomic global JNI caches, loop frame compaction, indy/condy bridges, runtime-keyed C CFG flattening & multi-TU native builds
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v1.3.0`) — Polymorphic Rust bytecode VM & obfuscator with 30-slot v2 policies, key-release proofs, Dijkstra CFG step floors, quadratic MBA & silent ARX tamper diffusion
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v1.3.0`) — Zero-unsafe AST CFG-flattening & Windows runtime anti-tamper crate with `LdrLockLoaderLock` PEB pinning, PE/IAT/Segment Heap checks, Trailer v2 & TPM 2.0 DPoP attestation
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.0.0`) — Zero-dependency Python LLM & agent evaluation harness with OpenAI/Anthropic/Gemini/Ollama adapters, multi-turn tool loops, USD cost caps, SQLite WAL caching & single-file HTML dashboards

**Stack**

`Rust` · `Tauri v2` · `Win32 / UEFI / PE32+` · `Java / ASM 9` · `C11 / JNI` · `TypeScript / Next.js 16` · `Cloudflare Workers` · `Python` · `Applied AI`

---

[kiwitweaks.net](https://kiwitweaks.net) · [kxwie-studios.github.io](https://kxwie-studios.github.io) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
