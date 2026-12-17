# AEGIS AI v1.0.0 — Release Notes

**Product**: AEGIS AI (Modular Windows 11 Desktop Command Center)
**Version**: `1.0.0` (`AssemblyVersion` / `FileVersion`: `1.0.0.0`, SQLite Schema `v11`)
**Target Platform**: Windows 11 x64 (`win-x64`, `.NET 10`)
**Code-Signing Status**: **Unsigned** — Authenticode signature verification and trusted publisher distribution are pending.

---

## Overview

AEGIS AI v1.0.0 completes all 15 phases of the original AEGIS architecture:
- Modular Foundation, Config Engine (`18` hot-reloadable validated JSON schemas), SQLite persistence (`72` tables across schema `v1`–`v11`), DPAPI credential storage, and Permission Engine.
- **Hardware Intelligence**: CPU (per-core, clocks, temps where supported), NVIDIA GPU (NVML), Intel GPU, RAM, and NVMe/Storage telemetry with explicit `"Unavailable"` fallback.
- **Gaming Intelligence & Optimizer**: Game session tracking, CPU/GPU bottleneck evidence analysis, background process impact, and profile management.
- **Process Intelligence**: Live tree/parent-child discovery, resource sampling, Startup inspection, rule-based risk analysis, and safe process actions.
- **Cybersecurity Center**: Defender Antivirus, Firewall rules, Security Posture score, Event Log inspection, VirusTotal threat intelligence, and Web Protection status.
- **Windows Control Center**: System info, power plans, safe temp cleanup (`PathGuard`), Windows Services, Updates, and Installed Apps inventory.
- **AI System Manager & Coding Assistant**: Multi-provider routing (`OpenAiCompatible`, `GoogleGemini`, `LocalOpenAiCompatible`/Ollama), prompt-injection guardrails, workspace-bounded coding agent with explicit patch diffs & command allowlist.
- **Network Intelligence**: Adapter inventory, throughput deltas, TCP/UDP port/connection correlation (`iphlpapi`), DNS & ping diagnostics.
- **Recovery & Centralized Logging**: Serilog `.log`/`.jsonl` viewer, health monitoring, crash tracking, SHA-256 verified snapshot backups, and pre-migration database safeguards.
- **Automation Engine**: Multi-trigger scheduled/event/manual workflows with dry-run, retry, and permission enforcement.
- **Plugin Ecosystem**: Isolated `.NET` `AssemblyLoadContext` SDK plugins (`AEGIS.SamplePlugin`) with fail-closed trust defaults and least-privilege grants.
- **Unified Design System & Deployment**: Dark/Light/System adaptive theme, WCAG contrast checks, per-user Inno Setup installer (`AEGIS-Setup-1.0.0-win-x64-unsigned.exe`), and portable `win-x64` ZIP archives.

## Important Disclosures & Pending Validation

- **Unsigned Artifacts**: Installers and portable executables are currently unsigned and will trigger Windows SmartScreen warnings until signed with a trusted Authenticode certificate.
- **Physical Hardware Verification Pending**: While the full solution builds cleanly and passes automated tests + unattended Windows CI installer verification on `windows-latest`, interactive WPF rendering, real Intel Core i5-11400H Ring0 sensors, NVIDIA RTX 2050 NVML telemetry, UAC Level 3 Defender/Restore Point elevation, and live gaming benchmarks remain pending on physical Windows 11 hardware (ASUS TUF Gaming F17 target laptop).
