### Lukas Seidl

Software engineer and cybersecurity specialist in Salzburg, Austria.

I built a visitor management system, an internal sales AI agent, and worked on application security at **Siconnex** in summer 2026, and I am joining **Red Bull IT** in 2027. Outside of work I spend most of my time on Windows internals, LLVM/JVM bytecode protection, PE32+ packing and unpacking, and native desktop tools.

**Main product**

- [**KiwiTweaks**](https://www.kiwitweaks.net) (`v2.6.3`): Native Windows 10/11 tuning app (permanent Free tier + one-time Premium) written in Rust and Tauri v2 with a Next.js 16 and Cloudflare Workers backend. Ships a 299-item hardware-filtered catalog (270 reversible optimizations, 23 repairs, and 6 cleaners), 40 vetted AMI Aptio IV/V UEFI BIOS rules plus Universal Firmware Mode, PCIe MSI-X controls, 0.507ms auto-boost across 38 titles, and local WAL SQLite + VSS rollback. Hardened with `kiwi-vm` and `kiwi-shield` ([releases & checksums](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open source**

- [**kiwi-llvm**](https://github.com/Kxwie-Studios/kiwi-llvm) (`v2.0.0`): 14-pass LLVM 18-23 New Pass Manager obfuscation plugin for C, C++, and nightly Rust with a lazy 16-slot 24-round ARX KDF pool, 56-handler / 3-hub dynamic VM with rolling-key registers, disguised-twin Rivest degree-3 and Feistel BCF predicates, full-width Hensel-Newton quadratic MBA, decoy-padded split data tables, and Full/Thin LTO support.
- [**kiwi-pack**](https://github.com/Kxwie-Studios/kiwi-pack) (`v2.0.0`): Zero-unsafe Rust PE32+ EXE and DLL packer and local desktop workbench with optimal-parse LZ4-Max, adaptive x86_64 BCJ+Jcc and stride-4/8 Delta pre-filters, chained-key `arx-cbc`, batch mode, lossless BLAKE3 static unpack, and a transparent W^X `--challenge` CFF stub with hash-derived OEP and up to 8-insn stolen OEP.
- [**kiwi-dump**](https://github.com/Kxwie-Studios/kiwi-dump) (`v1.2.0`): Defensive Windows x64 memory forensics workbench, Auto-OEP unpacker (`VirtualProtect` + `VirtualAlloc` + `PAGE_GUARD`), and 4-pass forwarder `.kiwiiat` rebuilder with CLR/V8/Chakra/WARP runtime profiling, inline hook detour resolution, DVRT v1/v2 masking, YARA export, and `pe-lens` verification.
- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.5.0`): Zero-unsafe Rust PE32+ desktop workbench with SHA-256 Authentihash, paginated `.pdata`/Export function rail, split x86/x64/ARM64 disasm + CFG SVG, `/api/xrefs`, server-backed `/api/diff`, `.NET` CLR metadata, live wildcard search, and YARA export.
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v3.0.0`): 25-pass Java 17+ bytecode obfuscator on ASM 9 with a 2-tier nested register Mini-VM (27 MBA/blinded ALU aliases, rolling-key `long[]` registers), 2-share `StackWalker`-bound static array shielding, polymorphic ephemeral strings, disguised-twin Rivest predicates, Quilt/Fabric/NeoForge/Bukkit/`@Mixin` guards, `CheckClassAdapter` verification, and line-disambiguated ProGuard retrace.
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v2.0.0`): Java-to-C11 JNI compiler for JDK 17+ outputting parallel C11 translation units or an embedded 122-handler native register VM, with 1.25 KiB `.rdata` whitebox nibble T-boxes, dual truth-table synthesized 3-var MBA, disguised-twin 4-hub CFF, single-bootstrap relocated loader, `--llvm-plugin` chaining, and `-Xcheck:jni` verification.
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v2.0.0`): Build-secret polymorphic Rust bytecode VM (62 ops, 89 monitored body targets) with an 8-round 4-lane whitebox Feistel KDF, encoded-domain blinded execution, 4-table burst dispatch, rolling-XOR heap `KeyVault`, and silent ARX poison diffusion.
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v2.0.0`): Zero-unsafe AST CFG flattener and `black_box`-pinned MBA (`#[kiwi_obf]`), disguised-twin Rivest predicates, indirect x64 syscall anti-debug, multi-factor `.kwsec` TLV vault v2 (`KWSIGV3!`), `kiwi-shield-seal` PE sealer CLI, `PEB.ApiSetMap` v6 pinning, and low-S CNG TPM 2.0 DPoP signing.
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.2.0`): Zero-dependency Python LLM and agent eval runner with record/replay JSONL cassettes, paired bootstrap CIs, stateful `mock_tools`, prompt-cached billing, `evalspec matrix` Pareto charts, JUnit/SARIF output, and flat desktop HTML workbenches.

**Languages**

`Rust` · `C` · `C++` · `C#` · `Java` · `Python` · `TypeScript` · `JavaScript` · `HTML` · `CSS` · `PowerShell` · `Batch`

---

[Portfolio](https://kxwie-studios.github.io) · [CV](https://kxwie-studios.github.io/cv.html) · [kiwitweaks.net](https://kiwitweaks.net) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
