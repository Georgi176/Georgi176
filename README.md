# Georgiy Manukyan

**Systems & Backend Engineer** — `C11` | `Computer Architecture` | `POSIX / Linux` | `Python` | `Docker`

Building novel fault-tolerant computer architectures, low-level network services, and embedded humanitarian systems. Focused on deterministic performance, hardware-enforced memory safety, and zero-dependency C11 engineering.

![C11](https://img.shields.io/badge/C11-0D1117?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20POSIX-0D1117?style=flat-square&logo=linux&logoColor=white)
![Python](https://img.shields.io/badge/Python%203.12+-0D1117?style=flat-square&logo=python&logoColor=white)
![CMake](https://img.shields.io/badge/CMake%20%2F%20CTest-0D1117?style=flat-square&logo=cmake&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-0D1117?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0D1117?style=flat-square&logo=githubactions&logoColor=white)

---

## Architecture Research & Humanitarian Systems (C11)

Original systems-engineering architectures designed for real-world resilience, compiled under `-std=c11 -Wall -Wextra -Wpedantic -Werror` and continuously verified with unit tests, `cppcheck`, `Valgrind` (0 leaks), and GitHub Actions CI.

| Repository | Problem & Architectural Innovation | Key Internals | Build |
| :--- | :--- | :--- | :---: |
| **[metab-vm-c](https://github.com/Georgi176/metab-vm-c)** | **Chronometabolic Computing**: non-von-Neumann living memory where stale data decays to apoptosis and conflicts trigger homeostasis | FPU-free exponential half-life decay, confidence-propagating arithmetic, metabolic ATP dormancy gating, contradiction fever fusion | [![CI](https://github.com/Georgi176/metab-vm-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/metab-vm-c/actions/workflows/ci.yml) |
| **[causal-rev-c](https://github.com/Georgi176/causal-rev-c)** | Surgical Time-Travel for Memory: unwinding and patching only poisoned inputs without global rollback | Reversible execution log, 64-bit causal provenance light-cones, exact boundary witnesses for bit-identical counterfactual patch-replay | [![CI](https://github.com/Georgi176/causal-rev-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/causal-rev-c/actions/workflows/ci.yml) |
| **[aegis-cpu-c](https://github.com/Georgi176/aegis-cpu-c)** | Eliminating memory-safety exploits in silicon via a Dual-Stack Capability-Tagged Microarchitecture | Gate-level Half/Full Adder ALU, `RFLAGS`, hardware-isolated Shadow Return Stack (anti-ROP), epoch-tagged capability bounds & UAF traps | [![CI](https://github.com/Georgi176/aegis-cpu-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/aegis-cpu-c/actions/workflows/ci.yml) |
| **[ecc-ram-c](https://github.com/Georgi176/ecc-ram-c)** | Preventing silent data corruption in aerospace/medical RAM via Predictive Bit-Flip Quarantine (`ASQ-ECC`) | Exhaustive `(13,8)` SEC-DED Extended Hamming codec, per-frame fault heat tracking, autonomous live page migration to hot-spare frames | [![CI](https://github.com/Georgi176/ecc-ram-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/ecc-ram-c/actions/workflows/ci.yml) |
| **[mesh-sos-c](https://github.com/Georgi176/mesh-sos-c)** | Zero-infrastructure disaster rescue comms via Battery- & Hop-Aware Triage Routing (`BHTR`) | 14-byte CRC-16-CCITT binary framing, ring-buffer deduplication, survival-reserve battery mode prioritizing `SOS_CRITICAL` beacons | [![CI](https://github.com/Georgi176/mesh-sos-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/mesh-sos-c/actions/workflows/ci.yml) |
| **[watergrid-edge-c](https://github.com/Georgi176/watergrid-edge-c)** | Reducing municipal drinking-water loss via FPU-Free Hydraulic Wavefront Triangulation (`EDHWA`) | Pure integer sliding baseline, Negative Pressure Wave (`NPW`) leak localization, automated burst valve isolation | [![CI](https://github.com/Georgi176/watergrid-edge-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/watergrid-edge-c/actions/workflows/ci.yml) |
| **[microgrid-sched-c](https://github.com/Georgi176/microgrid-sched-c)** | Preventing clinic/village blackouts via OS-Inspired Priority Energy Scheduling (`DAPEPS`) | Strict criticality tiers (`TIER_0_LIFE_SUPPORT` hard battery reserve), Earliest Deadline First (`EDF`) load arbitration, zero heap footprint | [![CI](https://github.com/Georgi176/microgrid-sched-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/microgrid-sched-c/actions/workflows/ci.yml) |

---

## Core Systems & Networking (C11 / Linux)

| Repository | Architecture & Scope | Key Internals | Build |
| :--- | :--- | :--- | :---: |
| **[memkv-c](https://github.com/Georgi176/memkv-c)** | In-memory Key-Value store and concurrent TCP server | FNV-1a hash table with dynamic rehashing, key TTL expiration, append-only file (AOF) persistence, `poll()` event loop | [![CI](https://github.com/Georgi176/memkv-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/memkv-c/actions/workflows/ci.yml) |
| **[picohttpd-c](https://github.com/Georgi176/picohttpd-c)** | Lightweight HTTP/1.1 server and live Linux telemetry API | Non-blocking `poll()` multiplexing, strict request parser, path-traversal protection, static asset serving, JSON `/health` and `/api/sys` endpoints | [![CI](https://github.com/Georgi176/picohttpd-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/picohttpd-c/actions/workflows/ci.yml) |
| **[sysprobe-c](https://github.com/Georgi176/sysprobe-c)** | Linux system, process, and filesystem metadata inspector | Direct `/proc` parsing for CPU/memory/PCB state, POSIX `stat()` inode and permission inspection (`cpu`, `mem`, `ps`, `stat`) | [![CI](https://github.com/Georgi176/sysprobe-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/sysprobe-c/actions/workflows/ci.yml) |
| **[c-algolab](https://github.com/Georgi176/c-algolab)** | Core data structures, bitwise utilities, and algorithms library | Heap-allocated dynamic vector (`IntVec`), binary search, CPU endianness detection, bounded string primitives, `CMake + CTest` | [![CI](https://github.com/Georgi176/c-algolab/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/c-algolab/actions/workflows/ci.yml) |

---

## Backend & Automation (Python / SQLite / Docker)

| Repository | System Purpose | Technical Highlights | Build |
| :--- | :--- | :--- | :---: |
| **[tg-paywall-bot](https://github.com/Georgi176/tg-paywall-bot)** | Subscription billing and private channel access control | `HMAC-SHA256` webhook verification, idempotent payment processing, subscription stacking, referral accounting, Docker | [![CI](https://github.com/Georgi176/tg-paywall-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-paywall-bot/actions/workflows/ci.yml) |
| **[tg-booking-crm](https://github.com/Georgi176/tg-booking-crm)** | Appointment scheduling engine and mini-CRM | Conflict-free time-slot calculation, service duration and break handling, daily schedule management, Docker | [![CI](https://github.com/Georgi176/tg-booking-crm/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-booking-crm/actions/workflows/ci.yml) |
| **[tg-shop-bot](https://github.com/Georgi176/tg-shop-bot)** | Transactional e-commerce storefront and order backend | Atomic SQLite stock reservations, cart state management, percentage/fixed promo codes, admin analytics, Docker | [![CI](https://github.com/Georgi176/tg-shop-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-shop-bot/actions/workflows/ci.yml) |
| **[pharmacy-stock-alert](https://github.com/Georgi176/pharmacy-stock-alert)** | End-of-day inventory monitoring and alert pipeline | Threshold-based low-stock and out-of-stock classification, deterministic reporting, automated tests | [![CI](https://github.com/Georgi176/pharmacy-stock-alert/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/pharmacy-stock-alert/actions/workflows/ci.yml) |

---

## Technical Stack & Core Foundations

| Domain | Technologies & Concepts |
| :--- | :--- |
| **Languages** | `C11`, `C++`, `x86-64 / IA-32 Assembly`, `Python 3.12+`, `Bash`, `SQL` |
| **Computer Architecture** | Instruction Cycle (Fetch-Decode-Execute-Mem-WB), IA-32/x86-64 Registers (`RIP`, `RFLAGS`, `ZF/CF/SF/OF/AF/PF`), Stack, Memory Hierarchy (`L1-L3`, RAM, Virtual Memory `PTBR`/`STBR`) |
| **Digital Logic** | Binary & Two's Complement Arithmetic, Boolean Algebra, Half/Full Adders, 8-bit/32-bit Ripple-Carry Adder/Subtractor, SEC-DED Hamming ECC |
| **Systems & Networking** | `POSIX Sockets`, `poll()`, `HTTP/1.1`, `TCP/IP`, `Linux /proc`, `dmesg`, `lsblk`, `SQLite` |
| **Verification & Tooling** | `GCC`, `Clang`, `CMake`, `CTest`, `Make`, `Valgrind`, `cppcheck`, `GDB`, `tmux`, `Docker`, `GitHub Actions` |
