> This profile mirrors my GitLab at https://git.airies.net/vifair22.
> These repos are read-only mirrors - large data blobs (>95 MB) are stripped
> from the history here but preserved on GitLab. Head there for the source of
> truth.

## About

Hello! I'm a systems-level software engineer who likes building small,
focused tools that do one thing well, close to the metal.

The project I'm proudest of is falcon-boot: an auditable multi-boot loader
for UEFI on x86-64 and AArch64, with a 32-bit x86 BIOS loader alongside, a
distilled Ventoy.
Drag an ISO onto the stick and it boots; it also boots a personal encrypted
OS off a LUKS2 partition behind one passphrase, and keeps Secure Boot intact
by routing every launch through shim. falcon-asm, a language server for GNU
assembler x86 source, grew out of writing its real-mode and long-mode code.

C is my favorite language and where I'm most at home. Lately I've been
writing a lot of Go for daemons and CLIs. I reach for TypeScript and Python
when web and scripting work calls for it.

This is where I put my hobby projects, in case any are good enough to be
worth someone else's time.

## Top languages

[![C](https://img.shields.io/static/v1?label=C&message=44.1%25&color=A8B9CC&style=flat-square&logo=c&logoColor=white)](languages/c.md)  
[![Go](https://img.shields.io/static/v1?label=Go&message=25.6%25&color=00ADD8&style=flat-square&logo=go&logoColor=white)](languages/go.md)  
[![TypeScript](https://img.shields.io/static/v1?label=TypeScript&message=8.9%25&color=3178C6&style=flat-square&logo=typescript&logoColor=white)](languages/typescript.md)  
[![Python](https://img.shields.io/static/v1?label=Python&message=7.0%25&color=3776AB&style=flat-square&logo=python&logoColor=white)](languages/python.md)  
[![Shell](https://img.shields.io/static/v1?label=Shell&message=5.2%25&color=4EAA25&style=flat-square&logo=gnubash&logoColor=white)](languages/shell.md)  
[![Assembly](https://img.shields.io/static/v1?label=Assembly&message=2.5%25&color=6E4C13&style=flat-square)](languages/assembly.md)  
[![Swift](https://img.shields.io/static/v1?label=Swift&message=1.0%25&color=F05138&style=flat-square&logo=swift&logoColor=white)](languages/swift.md)  
[![JavaScript](https://img.shields.io/static/v1?label=JavaScript&message=0.8%25&color=F7DF1E&style=flat-square&logo=javascript&logoColor=white)](languages/javascript.md)

<sub>Computed via cloc across my public + private repos. Top 8 shown; 1,127,073 LOC in this slice.</sub>

## Project highlights

**[falcon-boot](https://git.airies.net/vifair22/falcon-boot)** - An auditable multi-boot loader for UEFI on x86-64 and AArch64, with a 32-bit x86 BIOS loader alongside: a distilled Ventoy. Drag-and-drop ISO booting, a personal encrypted OS booted off a LUKS2 partition behind one passphrase, and Secure Boot kept intact by routing every launch through shim (C + x86 assembly).

**[falcon-asm](https://git.airies.net/vifair22/falcon-asm)** - A language server for GNU assembler (GAS) x86 AT&T-syntax source: hover docs for mnemonics, registers and directives with ISA level and flags, semantic highlighting, and macro and include resolution. Project-agnostic, though it grew out of writing falcon-boot's assembly (Go).

**[1brc-c](https://git.airies.net/vifair22/1brc-c)** - 1 Billion Row Challenge in pure C17. AVX2/AVX-512 branchless parsing, lock-free multithreaded aggregation, hand-tuned hash and CMOV min/max. ~13 GB/s end-to-end on a Ryzen 9 5900X, memory-bound past that point (C + AVX2/AVX-512).

**[c-backup](https://git.airies.net/vifair22/c-backup)** - Deduplicating filesystem backup in C with SIMD intrinsics on hot paths. Content-addressed by SHA-256, metadata-exact (xattrs, ACLs, hardlinks, sparse files), streams arbitrarily large files. O(n) change detection across millions of inodes (C).

**[dns-encrypted-proxy](https://git.airies.net/vifair22/dns-encrypted-proxy)** - Lightweight DNS-to-encrypted forward proxy in C. Listens UDP/TCP, forwards over DoH (HTTP/1.1, /2, /3), DoT, or DoQ. In-memory TTL cache with admission filtering, priority-ordered upstream dispatch with deadlines, lifecycle state machine for connection members. Fault-injection test suite, microbenchmarks, E2E benchmarks, Prometheus metrics with a Grafana dashboard (C).

**[airies-ups-c](https://git.airies.net/vifair22/airies-ups-c)** - UPS monitoring daemon in C targeting APC SMT/SRT over both HID and MODBUS. Systemd-managed, with a browser-facing frontend for live status (C + browser UI).

**[tp-fingerprint](https://git.airies.net/vifair22/tp-fingerprint)** - Fingerprint authentication for the ThinkPad T480's Synaptics reader and the C14 Chromebook's fingerprint MCU: a Go daemon, a small C PAM module, and a CLI, replacing the python-validity / fprintd stack with one program of its own (Go + C PAM).

## Recent activity

- 2026-12-21T04:49:44.574Z — opened: Build the signing appliance on Debian's 6.12 LTS kernel
- 2026-12-21T04:49:44.187Z — opened: Stop the USB controllers when nothing answers for them
- 2026-12-21T04:49:43.627Z — opened: Fail a Windows CD read when the disk does
- 2026-12-21T04:49:42.514Z — opened: Sign only the release the tag's pipeline built
- 2026-12-21T04:49:41.746Z — opened: Keep the MOK's private key out of /tmp

---
*Generated by [git-sync](https://git.airies.net/vifair22/git-sync) 0.1.0_20261221.0503.release 2026-12-21 · 43 public / 154 total repos*
