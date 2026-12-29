### Lukas Seidl

Software engineer and cybersecurity specialist in Salzburg, Austria.

I built a visitor management system, an internal sales AI agent, and worked on application security at **Siconnex** in summer 2026, and I am joining **Red Bull IT** in 2027. Outside of work I spend most of my time on Windows internals, LLVM/JVM bytecode protection, PE32+ packing and unpacking, and native desktop tools.

**Main product**

- [**KiwiTweaks**](https://kiwitweaks.net) (`v2.5.11`): Native Windows 10/11 tuning app written in Rust and Tauri v2 (with a Next.js 16 and Cloudflare Workers backend). Ships 360 hardware-filtered optimizations, fixes, and game profiles, 176+ AMI Aptio IV/V UEFI BIOS rules plus Universal Firmware Mode, PCIe MSI-X controls, 0.507ms auto-boost across 38 titles, and local WAL SQLite + VSS rollback. Hardened with `kiwi-vm` and `kiwi-shield` ([releases & checksums](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open source**

- [**kiwi-llvm**](https://github.com/Kxwie-Studios/kiwi-llvm) (`v1.2.0`): Modular LLVM 18-23 New Pass Manager obfuscation plugin for C, C++, and nightly Rust with ten ordered IR passes, priority-100 runtime key-schedule ctors, randomized string ciphers, 64/128-bit SIMD polynomial MBA barriers, and Full/Thin LTO support.
- [**kiwi-pack**](https://github.com/Kxwie-Studios/kiwi-pack) (`v1.3.0`): Zero-unsafe Rust PE32+ EXE and DLL packer and local desktop workbench with adaptive x86_64 BCJ (`E8`/`E9` + `0F 80..8F` `Jcc`) + LZ4-HC compression, SplitMix64-ARX stream cipher, runtime FNV-1a64 integrity verification, atomic `DllMain` once-guard, optional `.kiwipd` wiping, `bench` mode, and lossless BLAKE3 static unpack.
- [**kiwi-dump**](https://github.com/Kxwie-Studios/kiwi-dump) (`v1.2.0`): Defensive Windows x64 memory forensics workbench, Auto-OEP unpacker (`VirtualProtect` + `VirtualAlloc` + `PAGE_GUARD`), and 4-pass forwarder `.kiwiiat` rebuilder with CLR/V8/Chakra/WARP runtime profiling, inline hook detour resolution, DVRT v1/v2 masking, YARA export, and `pe-lens` verification.
- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.5.0`): Zero-unsafe Rust PE32+ desktop workbench with SHA-256 Authentihash, paginated `.pdata`/Export function rail, split x86/x64/ARM64 disasm + CFG SVG, `/api/xrefs`, server-backed `/api/diff`, `.NET` CLR metadata, live wildcard search, and YARA export.
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v2.6.0`): 22-pass Java 17+ bytecode obfuscator on ASM 9 with JPMS and Multi-Release JAR remapping, `ConstantDynamic` strings, state-machine CFF, Quilt/Fabric/NeoForge/Bukkit/`@Mixin` guards, `CheckClassAdapter` verification, and line-disambiguated JDK 9+ ProGuard retrace.
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v1.5.0`): Java-to-C11 JNI compiler for JDK 17+ with dead `jweak` eviction, `kn_pop_ret` `GlobalRef` safety, split `JNI_OnLoad` keys, per-build relocated loaders, `--llvm-plugin` chaining, and `-Xcheck:jni` verification.
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v1.5.0`): Build-keyed polymorphic Rust bytecode VM with `kiwi_vm_policy!` macro and private sealed `ExecutionProof` where tamper bits mix into a sticky ARX poison word so derived release keys diverge without a patchable branch.
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v1.5.0`): Zero-unsafe AST CFG flattener (`#[kiwi_obf]`), indirect x64 syscall anti-debug dispatcher, DLL-safe PE/vault integrity, `kiwi-shield-seal` PE sealer CLI, `PEB.ApiSetMap` v6 pinning, and low-S CNG TPM 2.0 DPoP signing.
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.2.0`): Zero-dependency Python LLM and agent eval runner with record/replay JSONL cassettes, paired bootstrap CIs, stateful `mock_tools`, prompt-cached billing, `evalspec matrix` Pareto charts, JUnit/SARIF output, and flat desktop HTML workbenches.

**Stack**

`Rust` · `C++17 / LLVM` · `Java (17/21/25)` · `C11 / JNI` · `Win32 / PE32+ / UEFI` · `TypeScript` · `Next.js 16` · `Cloudflare Workers` · `Python`

---

[Portfolio](https://kxwie-studios.github.io) · [CV](https://kxwie-studios.github.io/cv.html) · [kiwitweaks.net](https://kiwitweaks.net) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
