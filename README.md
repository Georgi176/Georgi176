# Georgiy Manukyan

**Systems & Backend Engineer** — `C11` | `POSIX / Linux` | `Python` | `Docker`

Building low-level network services, in-memory storage engines, Linux system diagnostics, and transactional backend automation. Focused on deterministic performance, memory safety, and zero-dependency core architectures.

![C11](https://img.shields.io/badge/C11-0D1117?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20POSIX-0D1117?style=flat-square&logo=linux&logoColor=white)
![Python](https://img.shields.io/badge/Python%203.12+-0D1117?style=flat-square&logo=python&logoColor=white)
![CMake](https://img.shields.io/badge/CMake%20%2F%20CTest-0D1117?style=flat-square&logo=cmake&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-0D1117?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0D1117?style=flat-square&logo=githubactions&logoColor=white)

---

## Systems & Networking (C11 / Linux)

Zero-dependency C11 repositories compiled under `-std=c11 -Wall -Wextra -Wpedantic -Werror` and continuously verified with unit tests, `cppcheck`, `Valgrind` (0 memory leaks), and GitHub Actions CI.

| Repository | Architecture & Scope | Key Internals | Build |
| :--- | :--- | :--- | :---: |
| **[memkv-c](https://github.com/Georgi176/memkv-c)** | In-memory Key-Value store and concurrent TCP server | FNV-1a hash table with dynamic rehashing, key TTL expiration, append-only file (AOF) persistence, `poll()` event loop | [![CI](https://github.com/Georgi176/memkv-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/memkv-c/actions/workflows/ci.yml) |
| **[picohttpd-c](https://github.com/Georgi176/picohttpd-c)** | Lightweight HTTP/1.1 server and live Linux telemetry API | Non-blocking `poll()` multiplexing, strict request parser, path-traversal protection, static asset serving, JSON `/health` and `/api/sys` endpoints | [![CI](https://github.com/Georgi176/picohttpd-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/picohttpd-c/actions/workflows/ci.yml) |
| **[sysprobe-c](https://github.com/Georgi176/sysprobe-c)** | Linux system, process, and filesystem metadata inspector | Direct `/proc` parsing for CPU/memory/PCB state, POSIX `stat()` inode and permission inspection (`cpu`, `mem`, `ps`, `stat`) | [![CI](https://github.com/Georgi176/sysprobe-c/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/sysprobe-c/actions/workflows/ci.yml) |
| **[c-algolab](https://github.com/Georgi176/c-algolab)** | Core data structures, bitwise utilities, and algorithms library | Heap-allocated dynamic vector (`IntVec`), binary search, CPU endianness detection, bounded string primitives, `CMake + CTest` | [![CI](https://github.com/Georgi176/c-algolab/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/c-algolab/actions/workflows/ci.yml) |

---

## Backend & Automation (Python / SQLite / Docker)

Modular Python 3.12+ services with transactional SQLite storage, automated unit test suites, CLI demo modes, and containerized deployment.

| Repository | System Purpose | Technical Highlights | Build |
| :--- | :--- | :--- | :---: |
| **[tg-paywall-bot](https://github.com/Georgi176/tg-paywall-bot)** | Subscription billing and private channel access control | `HMAC-SHA256` webhook verification, idempotent payment processing, subscription stacking, referral accounting, Docker | [![CI](https://github.com/Georgi176/tg-paywall-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-paywall-bot/actions/workflows/ci.yml) |
| **[tg-booking-crm](https://github.com/Georgi176/tg-booking-crm)** | Appointment scheduling engine and mini-CRM | Conflict-free time-slot calculation, service duration and break handling, daily schedule management, Docker | [![CI](https://github.com/Georgi176/tg-booking-crm/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-booking-crm/actions/workflows/ci.yml) |
| **[tg-shop-bot](https://github.com/Georgi176/tg-shop-bot)** | Transactional e-commerce storefront and order backend | Atomic SQLite stock reservations, cart state management, percentage/fixed promo codes, admin analytics, Docker | [![CI](https://github.com/Georgi176/tg-shop-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/tg-shop-bot/actions/workflows/ci.yml) |
| **[pharmacy-stock-alert](https://github.com/Georgi176/pharmacy-stock-alert)** | End-of-day inventory monitoring and alert pipeline | Threshold-based low-stock and out-of-stock classification, deterministic reporting, automated tests | [![CI](https://github.com/Georgi176/pharmacy-stock-alert/actions/workflows/ci.yml/badge.svg)](https://github.com/Georgi176/pharmacy-stock-alert/actions/workflows/ci.yml) |

---

## Technical Stack & Standards

| Domain | Technologies & Practices |
| :--- | :--- |
| **Languages** | `C11`, `C++`, `Python 3.12+`, `Bash`, `SQL` |
| **Systems & Networking** | `POSIX Sockets`, `poll()`, `HTTP/1.1`, `TCP/IP`, `Linux /proc`, `SQLite` |
| **Verification & Tooling** | `GCC`, `Clang`, `CMake`, `CTest`, `Make`, `Valgrind`, `cppcheck`, `GDB` |
| **Infrastructure & CI** | `Linux`, `Docker`, `Docker Compose`, `Git`, `GitHub Actions` |
