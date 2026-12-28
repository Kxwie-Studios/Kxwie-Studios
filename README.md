### Lukas Seidl

Software engineer and cybersecurity specialist in Salzburg, Austria.

I built a visitor management system, an internal sales AI agent, and worked on application security at **Siconnex** in summer 2026, and I'm joining **Red Bull IT** in 2027. Most of my own time goes into Windows internals, LLVM/JVM bytecode protection, PE32+ packing and unpacking, and native desktop tools.

**Main product**

- [**KiwiTweaks**](https://kiwitweaks.net) (`v2.5.7`): Native Windows 10/11 tuning app written in Rust and Tauri v2 (with a Next.js 16 and Cloudflare Workers backend). Ships 360 hardware-filtered optimizations, fixes, and game profiles, 176+ AMI Aptio IV/V UEFI BIOS rules, PCIe MSI-X controls, 0.507ms auto-boost across 38 competitive titles, and local WAL SQLite + VSS rollback. Hardened with `kiwi-vm` and `kiwi-shield` ([releases & checksums](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open source**

- [**kiwi-llvm**](https://github.com/Kxwie-Studios/kiwi-llvm) (`v1.0.0`): Modular LLVM 18-23 New Pass Manager obfuscation plugin for C, C++, and nightly Rust with eight ordered IR passes (hybrid stack-wipe + ctor string encryption, BB split, 4-family BCF, decoy-padded ARX CFF, PIC/PIE-safe `indirectbr` and indirect calls, affine constant blinding, and nested MBA).
- [**kiwi-pack**](https://github.com/Kxwie-Studios/kiwi-pack) (`v1.0.0`): Zero-unsafe Rust PE32+ executable compressor and lossless static unpacker with strict W^X layout (`.kiwip0`/`.kiwip1`/`.kiwipd`), LZ4 + stream XOR masking, an 883-byte position-independent x86_64 stub handling ASLR relocations, imports, and TLS callbacks, and BLAKE3 integrity verification.
- [**kiwi-dump**](https://github.com/Kxwie-Studios/kiwi-dump) (`v1.0.0`): Defensive Windows x64 memory forensics scanner, Auto-OEP unpacker (`VirtualProtect` + `PAGE_GUARD`), and Scylla-style `.kiwiiat` rebuilder with live x86_64 hook disassembly diffs, local workstation UI, and built-in `pe-lens` verification.
- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.4.0`): Zero-unsafe Rust PE32+ inspector and local browser UI with `.pdata`/Export function exploration, on-demand x86/x64/ARM64 disasm + CFG SVG, .NET CLR metadata, live wildcard search, and YARA export.
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v2.5.0`): 22-pass Java 17+ bytecode obfuscator on ASM 9 with JPMS and Multi-Release JAR remapping, ConstantDynamic strings, state-machine CFF, Quilt/Fabric/NeoForge/Bukkit/@Mixin guards, `CheckClassAdapter` verification, and JDK 9+ ProGuard retrace.
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v1.4.0`): Java-to-C11 JNI compiler for JDK 17+ with per-build relocated loaders, weak global class caches, private `$kn_cd_*`/`$kn_id_*` bridges, JDK 17+ `RuntimeMXBean` anti-debug, and loop frame compaction under `-Xcheck:jni`.
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v1.4.0`): Build-keyed polymorphic Rust bytecode VM where tamper signals mix into a sticky ARX poison word so derived release keys diverge without a patchable branch.
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v1.4.0`): Zero-unsafe AST CFG flattener (`#[kiwi_obf]`) and Windows anti-tamper crate with `PEB.ApiSetMap` v6 resolution, `LdrLockLoaderLock` PEB pinning, `ntdll` syscall and Segment Heap checks, and low-S CNG TPM 2.0 DPoP signing.
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.1.0`): Zero-dependency Python LLM and agent eval runner with OpenAI Chat/Responses, Anthropic, Gemini, and Ollama adapters, TOML suites, `evalspec matrix` Pareto charts, McNemar diff gating, JUnit/SARIF output, and HTML trace reports.

**Stack**

`Rust` · `C++17 / LLVM` · `Java (17/21/25)` · `C11 / JNI` · `Win32 / PE32+ / UEFI` · `TypeScript` · `Next.js 16` · `Cloudflare Workers` · `Python`

---

[Portfolio](https://kxwie-studios.github.io) · [CV](https://kxwie-studios.github.io/cv.html) · [kiwitweaks.net](https://kiwitweaks.net) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
