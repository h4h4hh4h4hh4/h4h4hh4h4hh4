### Security Research & Detection Engineering

Independent security researcher focused on **Endpoint DFIR**, **Detection Engineering (Sigma / YARA)**, **Identity & Browser Telemetry**, and **RMM / Living-off-the-Land Abuse**.

#### Open-Source Tooling
- **[deepcarve](https://github.com/h4h4hh4h4hh4/deepcarve)** — Modular DFIR parser for NTFS Data Deduplication (`$MFT` + ChunkStore), Kubernetes CRIU checkpoints (`ghost-file-*.img` and ServiceAccount JWT carving), FTK `.ad1` containers, and `CryptnetUrlCache`, with Timesketch JSONL output and a zero-dependency read-only MCP stdio server.
- **[detections-from-the-field](https://github.com/h4h4hh4h4hh4/detections-from-the-field)** — Field-derived Sigma rules (Windows & Linux), Velociraptor VQL artifacts (`Windows.Forensics.QuickAssistWebView2.yaml`), and KAPE `.tkape` targets.
- **[rmm-forensics](https://github.com/h4h4hh4h4hh4/rmm-forensics)** — Dependency-free Python CLI and library for triaging modern Windows RMM and remote-assistance artifacts (Quick Assist WebView2 LevelDB & EVTX, Windows 11 PCA launch/exit correlation, Remote Utilities logs, and Dev/Cloudflared/Ngrok tunnels).
- **[ext-hound](https://github.com/h4h4hh4h4hh4/ext-hound)** — Static triage toolkit for Chromium/Edge malicious extensions, `NativeMessagingHosts` persistence, and Crashpad `.dmp` exception/stack analysis via PE `.pdata` tables.

#### Research Focus
- **RMM & Initial Access Telemetry:** Forensic recovery of WebView2 LevelDB session metadata, Azure Communication Services identifiers, and Windows 11 PCA execution timelines.
- **Browser & Identity Security:** Detection of extension-based session hijacking, WebSocket C2 channels, and user-writable native messaging bridges outside standard EDR visibility.
- **Detection-as-Code:** High-signal Sigma rules, KAPE triage targets, and reproducible artifact schemas for enterprise SOC and DFIR pipelines.
