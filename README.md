# Binary Ninja Extensions

A collection of open-source extensions for [Binary Ninja](https://binary.ninja/).

Every extension is independently installable via the **Extension Manager** (`Plugins > Manage Extensions`) or from its own repository. All extensions are pure Python, tested on Python 3.10–3.14, and work on Windows, macOS and Linux.

## Extensions

### Malware Analysis

| Extension | Description |
|-----------|-------------|
| [HashForge](https://github.com/y637F9QQ2x/hashforge) | Offline API-hash resolver (ROR13, CRC32, djb2, FNV, Murmur, 40+ algorithms) with inline ConstantRenderer, parametric hunting, XOR/seed solvers and custom algorithm DSL |
| [Anti-Analysis Seeker](https://github.com/y637F9QQ2x/anti-analysis-seeker) | Static detection of anti-debug, anti-VM and anti-sandbox checks |
| [IOC Harvester](https://github.com/y637F9QQ2x/ioc-harvester) | IOC extraction and validation with STIX 2.1 export and integer-to-IP ConstantRenderer |
| [Windows Syscall Resolver](https://github.com/y637F9QQ2x/syscall-resolver) | Detect and name direct/indirect NT syscall stubs with per-build SSN tables |

### Binary Patching

| Extension | Description |
|-----------|-------------|
| [Patch Ledger](https://github.com/y637F9QQ2x/patch-ledger) | Track, group, toggle and revert byte patches with IPS/IPS32/DIF/x64dbg/.1337/JSON import and export |

## Author

Kazuma Matsumoto

## License

Each extension is independently licensed under the MIT License.
