# My Blue Team & Sea-Floor Notes

A living collection of defensive security notes, commands, and workflows.

## Table of Contents
* [Network Analysis](#network-analysis)
  * [tcpdump](#tcpdump)
  * [tshark](#tshark)
* [Windows Internals](#windows-internals)
  * [Sysmon](#sysmon)

---

## Network Analysis

### [🔙](#table-of-contents) tcpdump
Command-line packet analyzer for capturing raw Layer 2–4 traffic off the wire.

**Usage:**
```bash
# Capture Ethernet headers (-e) without DNS resolution (-n)
sudo tcpdump -i eth0 -n -e -w capture.pcap
