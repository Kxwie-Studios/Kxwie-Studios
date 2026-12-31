### Lukas Seidl

Software engineer and cybersecurity specialist in Salzburg, Austria.

I built a visitor management system, an internal sales AI agent, and worked on application security at **Siconnex** in summer 2026, and I am joining **Red Bull IT** in 2027. Outside of work I spend most of my time on Windows internals, LLVM/JVM bytecode protection, PE32+ packing and unpacking, and native desktop tools.

**Main product**

- [**KiwiTweaks**](https://www.kiwitweaks.net) (`v2.6.3`): Native Windows 10/11 tuning app (permanent Free tier + one-time Premium) written in Rust and Tauri v2 with a Next.js 16 and Cloudflare Workers backend. Ships a 299-item hardware-filtered catalog (270 reversible optimizations, 23 repairs, and 6 cleaners), 40 vetted AMI Aptio IV/V UEFI BIOS rules plus Universal Firmware Mode, PCIe MSI-X controls, 0.507ms auto-boost across 38 titles, and local WAL SQLite + VSS rollback. Hardened with `kiwi-vm` and `kiwi-shield` ([releases & checksums](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open source**

- [**kiwi-llvm**](https://github.com/Kxwie-Studios/kiwi-llvm) (`v2.2.0`): 14-pass LLVM 18-23 New Pass Manager obfuscation plugin for C, C++, and nightly Rust with a lazy 16-slot 24-round ARX KDF pool + 2-share 256-byte S-box, S-box SPN opaque predicates, input-entangled S-box-ARX CFF and encoded-domain 56-handler VM, indexed stack-scratchpad MBA across all passes (0/7079 strict SiMBA collapses), and Full/Thin LTO support (CI green on Linux LLVM 18-20 and macOS ARM64 LLVM 23).
- [**kiwi-pack**](https://github.com/Kxwie-Studios/kiwi-pack) (`v2.0.0`): Zero-unsafe Rust PE32+ EXE and DLL packer and local desktop workbench with optimal-parse LZ4-Max, adaptive x86_64 BCJ+Jcc and stride-4/8 Delta pre-filters, chained-key `arx-cbc`, batch mode, lossless BLAKE3 static unpack, and a transparent W^X `--challenge` CFF stub with hash-derived OEP and up to 8-insn stolen OEP.
- [**kiwi-dump**](https://github.com/Kxwie-Studios/kiwi-dump) (`v1.2.0`): Defensive Windows x64 memory forensics workbench, Auto-OEP unpacker (`VirtualProtect` + `VirtualAlloc` + `PAGE_GUARD`), and 4-pass forwarder `.kiwiiat` rebuilder with CLR/V8/Chakra/WARP runtime profiling, inline hook detour resolution, DVRT v1/v2 masking, YARA export, and `pe-lens` verification.
- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.5.0`): Zero-unsafe Rust PE32+ desktop workbench with SHA-256 Authentihash, paginated `.pdata`/Export function rail, split x86/x64/ARM64 disasm + CFG SVG, `/api/xrefs`, server-backed `/api/diff`, `.NET` CLR metadata, live wildcard search, and YARA export.
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v3.2.0`): 25-pass Java 17+ bytecode obfuscator on ASM 9 with a C2-budgeted encoded-domain whitebox register Mini-VM (6 encrypted static S-box/nibble tables, `exec()` under 8 KB C2 limit), input-entangled CFF, `int[4]` array-bounced JVM MBA, `<clinit>`-minted 2-share static array shielding, polymorphic ephemeral strings, Quilt/Fabric/NeoForge/Bukkit/`@Mixin` guards, and `CheckClassAdapter` verification.
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v2.2.0`): Java-to-C11 JNI compiler for JDK 17+ outputting parallel C11 units or an embedded 122-handler encoded-domain native register VM, with a 2-share 256-byte `.rdata` S-box hashed into `kn_rdata_hash`, S-box SPN opaque predicates, input-entangled `_pacc` CFF, zero-unmasking nibble whitebox VM ALU, volatile scratchpad C MBA, per-build SplitMix constants, scrubbed string fields, `--llvm-plugin` chaining, and `-Xcheck:jni` verification.
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v2.2.0`): Build-secret polymorphic Rust bytecode VM (62 ops, 89 monitored body targets) with an 8-round whitebox Feistel KDF, input-entangled S-box-ARX `state_acc` domain evolution, stack-pinned XOR-masked `KeyVault`, 64-byte aligned 2-thread `execute_interlocked_bound` execution, `[AtomicU64; 4]` memory-bounced MBA, and silent ARX poison diffusion.
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v2.2.0`): `#![forbid(unsafe_code)]` AST CFG flattener, 2-share `.rdata` S-box SPN opaque predicates (0/105 Z3 cracked), and `[AtomicU64; 4]` memory-bounced MBA (`#[kiwi_obf]`), indirect x64 syscall anti-debug, multi-factor `.kwsec` TLV vault v2 (`KWSIGV3!`), zero-copy PE hashing, concurrent 2-thread `kiwi-vm` v2.2.0 attestation, background watchdog sweeps, `kiwi-shield-seal` CLI, and low-S TPM 2.0 DPoP signing.
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.2.0`): Zero-dependency Python LLM and agent eval runner with record/replay JSONL cassettes, paired bootstrap CIs, stateful `mock_tools`, prompt-cached billing, `evalspec matrix` Pareto charts, JUnit/SARIF output, and flat desktop HTML workbenches.

**Languages**

`Rust` · `C` · `C++` · `C#` · `Java` · `Python` · `TypeScript` · `JavaScript` · `HTML` · `CSS` · `PowerShell` · `Batch`

---

[Portfolio](https://kxwie-studios.github.io) · [CV](https://kxwie-studios.github.io/cv.html) · [kiwitweaks.net](https://kiwitweaks.net) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
