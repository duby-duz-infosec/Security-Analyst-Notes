# Sea-Floor Security: Field Notes & Primitives

A working knowledge base documenting raw wire, Windows, and Linux security primitives—verified hands-on without SIEM or GUI abstractions.

## Table of Contents
* [01 - The Wire (Networking)](#01---the-wire-networking)
* [02 - OS Primitives (Windows vs. Linux)](#02---os-primitives-windows-vs-linux)
* [03 - Telemetry & Forensics](#03---telemetry--forensics)
* [04 - Evasion & Manual Triage](#04---evasion--manual-triage)

---

## [🔙](#table-of-contents) 01 - The Wire (Networking)
* [Ethernet Frames, ARP & 802.1Q VLANs](./01-the-wire/ethernet-and-arp.md)
* [IPv4/IPv6 Headers, Fragmentation & TTL](./01-the-wire/ip-fragmentation-and-ttl.md)
* [TCP State Machine & Surgical BPF](./01-the-wire/tcp-state-and-bpf.md)
* [DNS & HTTP/1.1 Forensics](./01-the-wire/dns-and-http.md)
* [TLS Encrypted Metadata, JA3 & SMB](./01-the-wire/tls-metadata-and-smb.md)

## [🔙](#table-of-contents) 02 - OS Primitives (Windows vs. Linux)
* [User/Kernel Boundary & Syscalls](./02-os-primitives/kernel-and-syscalls.md)
* [Processes, Threads, Handles & `/proc`](./02-os-primitives/processes-and-handles.md)
* [Filesystems: NTFS `$MFT` vs. Linux VFS & Inodes](./02-os-primitives/filesystems-ntfs-vs-linux.md)
* [Persistence: Registry/Tasks vs. `systemd`/`cron`](./02-os-primitives/persistence-mechanisms.md)
* [Identity & MAC: Tokens/UAC vs. Capabilities & LSMs (SELinux/AppArmor)](./02-os-primitives/identity-and-mac.md)

## [🔙](#table-of-contents) 03 - Telemetry & Forensics
* [Native Logging: EVTX vs. `journald`/`syslog`](./03-telemetry-and-forensics/native-logging-evtx-journald.md)
* [Kernel Auditing: Sysmon vs. `auditd`](./03-telemetry-and-forensics/kernel-auditing-sysmon-auditd.md)
* [NSM: Suricata & Zeek](./03-telemetry-and-forensics/nsm-suricata-zeek.md)
* [RAM Forensics with Volatility 3](./03-telemetry-and-forensics/memory-forensics-volatility.md)

## [🔙](#table-of-contents) 04 - Evasion & Manual Triage
* [Endpoint Visibility: Callbacks, Minifilters, ETW & AMSI](./04-evasion-and-triage/endpoint-visibility-etw-amsi.md)
* [Manual Reversion & Live Triage Playbooks](./04-evasion-and-triage/manual-triage-playbooks.md)
