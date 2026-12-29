# Binary Ninja Extensions

A suite of 94 open-source Binary Ninja extensions (plugins) for reverse engineering and binary analysis. Each extension lives in its own repository and is installable on its own.

## Install

Extensions listed in the Binary Ninja community catalog install from the Extension Manager (`Plugins > Manage Extensions`). Every extension can also be installed by cloning its repository into your Binary Ninja user plugins folder.

## Extensions

### API, Hash and Symbol Resolution

- [HashForge](https://github.com/y637F9QQ2x/hashforge) - Offline API-hash resolver with inline constant rendering
- [API Typer](https://github.com/y637F9QQ2x/api-typer) - Name and type runtime-resolved APIs automatically
- [Windows Syscall Resolver](https://github.com/y637F9QQ2x/syscall-resolver) - Resolve direct and indirect NT syscalls by build
- [Ordinal Resolver](https://github.com/y637F9QQ2x/ordinal-resolver) - Resolve PE ordinal imports to names and types
- [COM GUID Resolver](https://github.com/y637F9QQ2x/com-guid-resolver) - Name COM GUIDs and type COM interface pointers

### Library and Function Identification

- [FLIRT Loader](https://github.com/y637F9QQ2x/flirt-loader) - Apply IDA FLIRT signatures in Binary Ninja
- [Library Fingerprint](https://github.com/y637F9QQ2x/lib-fingerprint) - Detect statically linked libraries and their versions, with SBOM export
- [Go Metadata Recovery](https://github.com/y637F9QQ2x/go-recover) - Recover Go function names, types and build info
- [Nim Recover](https://github.com/y637F9QQ2x/nim-recover) - Detect Nim binaries and recover demangled names, string literals, RTTI type names and per-package components
- [Legacy Demangler](https://github.com/y637F9QQ2x/legacy-demangler) - Demangles Borland, Delphi and CodeWarrior names
- [Magic Strings Namer](https://github.com/y637F9QQ2x/magic-strings) - Name functions from debug and log strings
- [Main Finder](https://github.com/y637F9QQ2x/entry-finder) - Find main, WinMain, DllMain and DriverEntry
- [Symbol Exporter](https://github.com/y637F9QQ2x/symbol-exporter) - Export names and types as ELF/DWARF symbols
- [PDB Export](https://github.com/y637F9QQ2x/pdb-export) - Export names, types and prototypes as a matched PDB
- [Symbol Map Import](https://github.com/y637F9QQ2x/map-import) - Import linker maps and text symbol lists
- [JNI Native Map](https://github.com/y637F9QQ2x/jni-natives) - Map Java native methods to their JNI functions
- [Function Start Patterns](https://github.com/y637F9QQ2x/func-patterns) - Find function starts with Ghidra bit patterns
- [Swift Metadata Recover](https://github.com/y637F9QQ2x/swift-recover) - Recover Swift types, fields and conformances
- [Nuitka Program Recovery](https://github.com/y637F9QQ2x/nuitka-recover) - Decode Nuitka constants and name module code
- [.NET ReadyToRun Symbols](https://github.com/y637F9QQ2x/dotnet-r2r-symbols) - Name native code in .NET ReadyToRun and C++/CLI
- [DWARF Source Lines](https://github.com/y637F9QQ2x/source-line-map) - Annotate addresses with DWARF source file:line
- [NativeAOT Method Map](https://github.com/y637F9QQ2x/nativeaot-method-map) - Name .NET NativeAOT methods from the method map
- [Rust Metadata Recover](https://github.com/y637F9QQ2x/rust-recover) - Recover Rust strings, panic sites and crates

### Strings and Indicators

- [String Decoder](https://github.com/y637F9QQ2x/string-decoder) - Decrypt strings with built-in and custom ciphers
- [String Recognizers](https://github.com/y637F9QQ2x/string-recognizers) - Finds Delphi, BSTR, UNICODE_STRING, std::string and stack strings, also in HLIL
- [IOC Harvester](https://github.com/y637F9QQ2x/ioc-harvester) - Extract and validate IOCs from binary strings
- [Network Order Constants](https://github.com/y637F9QQ2x/net-order) - Render network-byte-order integer constants as htons()/htonl()/inet_addr() via a type-driven ConstantRenderer
- [Crypto Finder](https://github.com/y637F9QQ2x/crypto-finder) - Find crypto algorithms by their constants
- [Key Material Finder](https://github.com/y637F9QQ2x/key-material-finder) - Find embedded keys, certificates and key blobs
- [Resource ID Xrefs](https://github.com/y637F9QQ2x/resource-id-xrefs) - Link resource ID call sites to resource text

### Control Flow, Exceptions and Dataflow

- [Exception Flow](https://github.com/y637F9QQ2x/exception-flow) - Recover SEH, MSVC C++ EH and DWARF/LSDA exception handlers (x86, x64, ARM)
- [Call Paths](https://github.com/y637F9QQ2x/call-paths) - Finds bounded call paths between functions
- [Dataflow Labels](https://github.com/y637F9QQ2x/dataflow-labels) - User-defined taint propagation over SSA
- [IL Rewrite Rules](https://github.com/y637F9QQ2x/il-rewrite-rules) - User-defined MLIL simplification rules
- [Boilerplate Hider](https://github.com/y637F9QQ2x/boilerplate-hider) - Hide stack-cookie, canary, CFG-check and stack-probe lines in HLIL
- [Constant Use](https://github.com/y637F9QQ2x/constant-use) - List the values passed to a function parameter
- [Jump Table Solver](https://github.com/y637F9QQ2x/jumptable-solver) - Specify switch idioms and repair jump tables

### Types, Structures and Naming

- [NT Native Types](https://github.com/y637F9QQ2x/nt-types) - Windows PEB/TEB/PE header types, ntdll prototypes and FS/GS access annotation
- [Struct Merge](https://github.com/y637F9QQ2x/struct-merge) - Merge duplicate structs with conflict resolution
- [Quick Rename](https://github.com/y637F9QQ2x/quick-rename) - Deterministic rule-based variable naming
- [Enum Forge](https://github.com/y637F9QQ2x/enum-forge) - Synthesize and apply an enum from the constants a variable is switched on, compared with, bit-tested against or assigned
- [Qt Metadata Recovery](https://github.com/y637F9QQ2x/qt-meta) - Recover Qt moc metadata (classes, signals, slots, properties, enums) from Qt5/Qt6 binaries without RTTI
- [Protobuf Descriptor Recovery](https://github.com/y637F9QQ2x/proto-recover) - Recover embedded protobuf descriptors into .proto files and label the generated descriptor tables and message code
- [BTF Type Import](https://github.com/y637F9QQ2x/btf-import) - Import Linux BTF types, prototypes and variables
- [Symbolic Constants](https://github.com/y637F9QQ2x/symbolic-constants) - Name constants with #define and enum names
- [VTable Hunter](https://github.com/y637F9QQ2x/vtable-hunter) - Find and type C++ vtables without RTTI

### Search, Coverage and Navigation

- [Deep Search](https://github.com/y637F9QQ2x/deep-search) - Hex, YARA, regex, text, integer and IL search
- [Xref Inspector](https://github.com/y637F9QQ2x/xref-inspector) - Cross-references classified by access type
- [Coverage Explorer](https://github.com/y637F9QQ2x/coverage-explorer) - Code coverage overlay with set algebra
- [Tenet Trace Explorer](https://github.com/y637F9QQ2x/trace-replay) - Load and explore Tenet-format execution traces (timeline scrubbing, register/memory state, prev/next memory access)
- [Byte Atlas](https://github.com/y637F9QQ2x/byte-atlas) - Hilbert curve and entropy binary visualization
- [Jump Next](https://github.com/y637F9QQ2x/jump-next) - Jump to the next or previous item of a kind
- [Hidden Ranges](https://github.com/y637F9QQ2x/hidden-ranges) - Collapse address ranges into one summary line

### Packers, Containers and PE Recovery

- [UPX Unpacker](https://github.com/y637F9QQ2x/upx-unpacker) - Unpack UPX-packed PE and ELF binaries
- [PE Rebuilder](https://github.com/y637F9QQ2x/pe-rebuilder) - Rebuild a PE file from a memory dump using its IAT
- [PE Anomaly Triage](https://github.com/y637F9QQ2x/pe-triage) - PE anomaly scoring and toolchain detection
- [Container Formats Pack](https://github.com/y637F9QQ2x/container-pack) - Identifies and extracts entries from archive, firmware and installer containers
- [Cortex-M Bring-up](https://github.com/y637F9QQ2x/cortexm-bringup) - Bring up raw Cortex-M firmware images
- [Kernel Image Loader](https://github.com/y637F9QQ2x/kernel-image-loader) - Load raw Linux kernel images with kallsyms names
- [RAM Init Recovery](https://github.com/y637F9QQ2x/ram-init-recover) - Rebuild initialized RAM from startup init tables
- [Linux eBPF Architecture](https://github.com/y637F9QQ2x/arch-linux-ebpf) - Disassemble and lift Linux kernel eBPF objects
- [ARM64X Hybrid Map](https://github.com/y637F9QQ2x/arm64x-views) - Map ARM64EC and ARM64X code ranges and thunks

### Anti-Analysis and Heap

- [Anti-Analysis Seeker](https://github.com/y637F9QQ2x/anti-analysis-seeker) - Detect anti-debug, anti-VM and anti-sandbox checks
- [Heap Lens](https://github.com/y637F9QQ2x/heap-lens) - glibc heap analyzer: chunks, arenas, tcache, free lists and corruption checks

### Patching and Session Tools

- [Patch Ledger](https://github.com/y637F9QQ2x/patch-ledger) - Track, group, toggle and export byte patches
- [Quick Actions](https://github.com/y637F9QQ2x/quick-actions) - Cycle constant displays, edit constants, step through variable uses
- [Work List](https://github.com/y637F9QQ2x/work-list) - Structured analysis TODO tracker in BNDB
- [Autosave](https://github.com/y637F9QQ2x/autosave) - Periodic database autosave with rolling backups
- [Log Timeline](https://github.com/y637F9QQ2x/log-timeline) - Timestamped filterable log console

### RPC, ALPC and COM

- [Custom ALPC Dispatcher Impersonation Gap](https://github.com/y637F9QQ2x/alpc-custom-dispatcher-impgap) - Per-function impersonation-gap verdict for custom ALPC dispatchers
- [Coercion Gadget Finder](https://github.com/y637F9QQ2x/coercion-gadget-finder) - Per-opnum RPC forced-authentication coercion-gadget verdict
- [COM MTA Shared-State Race Finder](https://github.com/y637F9QQ2x/com-mta-race) - Rank thread-unsafe method pairs of a COM coclass
- [Endpoint And Named-Object Squattability Map](https://github.com/y637F9QQ2x/endpoint-object-squattability) - Map first-writer endpoint and named-object squattability in a Windows binary
- [NDR Count-Invariant Checker](https://github.com/y637F9QQ2x/ndr-count-invariant) - Flag NDR count and size invariant violations
- [NDR Union Discriminant Auditor](https://github.com/y637F9QQ2x/ndr-union-discriminant) - Audit NDR union discriminant safety in PE images
- [RPC Security-Callback Triviality Verdict](https://github.com/y637F9QQ2x/rpc-callback-triviality) - Classify an RPC security callback: always-allow, attribute-blind or real-check
- [Server Identity Pin Gap](https://github.com/y637F9QQ2x/rpc-dcom-server-identity-pin-gap) - Per-call-site RPC/DCOM client server-identity pin-gap verdict
- [RPC Interface Inventory](https://github.com/y637F9QQ2x/rpc-interface-inventory) - List RPC server interfaces in PE files
- [RPC Opnum Range-Gap Finder](https://github.com/y637F9QQ2x/rpc-opnum-range-gap) - Find RPC opnums that escape a callback's range check
- [RPC Transport Reachability](https://github.com/y637F9QQ2x/rpc-transport-reachability) - Static transport-to-interface RPC exposure matrix
- [Wire-Identity Trust Flagger](https://github.com/y637F9QQ2x/wire-identity-trust) - Flag authz decisions trusting wire identities

### Kernel, Drivers and IOCTL

- [Driver Triage](https://github.com/y637F9QQ2x/driver-triage) - Recovers WDM/KMDF dispatch routines and IOCTL codes and flags IOCTL risks
- [IOCTL Access-Effect Divergence](https://github.com/y637F9QQ2x/ioctl-access-effect-divergence) - Find IOCTLs that require less access than they use
- [Access-Mode-Mismatch Pairing](https://github.com/y637F9QQ2x/ioctl-amm-pairing) - Find access-mode-mismatch LPE pairings in drivers
- [Mini-Filter Forced-Access-Check Omission](https://github.com/y637F9QQ2x/minifilter-forced-access) - Find mini-filter forced-access-check omissions
- [Ob-Handle AccessMode Confusion](https://github.com/y637F9QQ2x/ob-handle-accessmode-confusion) - Find Ob-handle AccessMode KernelMode confusions
- [Kernel Callback Inventory](https://github.com/y637F9QQ2x/kernel-callback-inventory) - List callbacks a Windows driver registers
- [ETW Trace Binder](https://github.com/y637F9QQ2x/etw-trace-binder) - Bind ETW event metadata to event-write call sites

### Impersonation, Trust and Confused Deputies

- [Impersonation Discipline Verdict](https://github.com/y637F9QQ2x/impersonation-discipline) - Classify a Windows handler's impersonation: return, level and revert discipline
- [Registry REG_LINK Confused-Deputy Sites](https://github.com/y637F9QQ2x/registry-reglink-deputy) - Per-site registry REG_LINK confused-deputy verdict
- [Reparse Redirection Guard Posture](https://github.com/y637F9QQ2x/reparse-redirection-guard-posture) - Map a Windows binary's reparse-follow and Redirection Guard open posture
- [Security Verdict Discipline](https://github.com/y637F9QQ2x/security-verdict-discipline) - Flag discarded, unbranched or deny-path security-predicate verdicts
- [Trust-Boundary Provenance Map](https://github.com/y637F9QQ2x/trust-boundary-provenance) - Per-handler input source trust-tier and boundary-read map

### Plugin Authoring

- [Author Devkit](https://github.com/y637F9QQ2x/plugin-devkit) - Lints plugin.json and READMEs, checks releases, scaffolds tested plugins

## License

Each extension has its own LICENSE file: MIT, except UPX Unpacker (GPL-2.0-or-later).

Copyright (c) 2026 Kazuma Matsumoto
