### Lukas Seidl

Software engineer and cybersecurity specialist in Salzburg, Austria.

I built a visitor management system, an internal sales AI agent, and worked on application security at **Siconnex** in summer 2026, and I'm joining **Red Bull IT** in 2027. Most of my own time goes into Windows internals, JVM bytecode, binary analysis, and native desktop tools.

**Main product**

- [**KiwiTweaks**](https://kiwitweaks.net) (`v2.5.0`): Native Windows 10/11 tuning app written in Rust and Tauri v2 (with a Next.js 16 and Cloudflare Workers backend). Ships 358 hardware-filtered tweaks, live AMI Aptio IV/V UEFI BIOS diffing, PCIe MSI-X controls, 0.50ms auto-boost across 38 games, and local WAL SQLite + VSS rollback. Hardened with `kiwi-vm` and `kiwi-shield` ([releases & checksums](https://github.com/Kxwie-Studios/kiwitweaks-releases)).

**Open source**

- [**pe-lens**](https://github.com/Kxwie-Studios/pe-lens) (`v2.3.0`): Zero-unsafe Rust PE32+ inspector and local browser UI with x86/x64/ARM64 entry-point disasm, clickable CFG SVG, .NET CLR metadata, live wildcard search, and YARA export.
- [**kiwi-guard**](https://github.com/Kxwie-Studios/kiwi-guard) (`v2.4.0`): 22-pass Java 17+ bytecode obfuscator on ASM 9 with ConstantDynamic strings, state-machine CFF, Quilt/Fabric/NeoForge/@Mixin guards, `CheckClassAdapter` verification, and ProGuard retrace.
- [**kiwi-native**](https://github.com/Kxwie-Studios/kiwi-native) (`v1.3.0`): Java-to-C11 JNI compiler for JDK 17+ with private `$kn_cd_*`/`$kn_id_*` bridges, atomic handle caches, loop frame compaction under `-Xcheck:jni`, and parallel C translation units.
- [**kiwi-vm**](https://github.com/Kxwie-Studios/kiwi-vm) (`v1.3.0`): Build-keyed polymorphic Rust bytecode VM where tamper signals mix into a sticky ARX poison word so derived release keys diverge without a patchable branch.
- [**kiwi-shield**](https://github.com/Kxwie-Studios/kiwi-shield) (`v1.3.0`): Zero-unsafe AST CFG flattener (`#[kiwi_obf]`) and Windows anti-tamper crate with `LdrLockLoaderLock` PEB pinning, `ntdll` syscall and Segment Heap checks, and CNG TPM 2.0 DPoP signing.
- [**evalspec**](https://github.com/Kxwie-Studios/evalspec) (`v2.0.0`): Zero-dependency Python LLM and agent eval runner with OpenAI, Anthropic, Gemini, and Ollama adapters, multi-turn mock tool loops, SQLite caching, USD cost caps, and standalone HTML diff reports.

**Stack**

`Rust` · `Java (17/21/25)` · `C11 / JNI` · `Win32 / PE32+ / UEFI` · `TypeScript` · `Next.js 16` · `Cloudflare Workers` · `Python`

---

[Portfolio](https://kxwie-studios.github.io) · [CV](https://kxwie-studios.github.io/cv.html) · [kiwitweaks.net](https://kiwitweaks.net) · [lukas.seidl1304@icloud.com](mailto:lukas.seidl1304@icloud.com)
