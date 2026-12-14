# PRXShield (macOS)

<img width="1145" height="1006" alt="Screen Shot 2026-12-13 at 11 18 37 PM" src="https://github.com/user-attachments/assets/57f2b563-e0ff-48fa-a07c-d5ec4cf7e9df" />

A lightweight native macOS antivirus / antimalware app powered by the open-source **PRX-SD** (`openprx/prx-sd`) Rust detection engine.

## Why PRX-SD?

- **Multi-layer Detection Pipeline**:
  1. **LMDB Hash Lookup**: $O(1)$ memory-mapped SHA-256 & MD5 signature matching.
  2. **Binary Format Parsing**: Native parsing for **Mach-O** (`x86_64` / `arm64`), PE, ELF, PDF, Office, and ZIP/archives.
  3. **YARA-X Rules**: Pure-Rust YARA-X compiler & scanner, including macOS-specific threat rules (`macos_malware.yar`: XCSSET, Shlayer, Silver Sparrow, macOS backdoors), ransomware, trojan, packer, and EICAR rules.
  4. **Heuristic & Entropy Scoring**: Flags packed/obfuscated payloads and suspicious patterns.
- **macOS FSEvents Real-Time Shield**: Watches folders such as `~/Downloads`, `~/Desktop`, and `/tmp` for newly created or modified files and scans them automatically.
- **AES-256-GCM Quarantine Vault**: Isolates detected threats in an encrypted vault with restore and permanent delete support.


## macOS Real-Time Shield Note

On macOS, `FSEvents` notifies immediately after a file is written or created (`post-write` inspection). True pre-execution blocking (`ES_ACTION_TYPE_AUTH`) requires an Apple-signed Endpoint Security System Extension entitlement.

