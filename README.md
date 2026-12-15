# DHCP-lab

A C++ simulator for the DHCP protocol and its security.

It models the DORA exchange (Discover, Offer, Request, Acknowledge) with the core DHCP options (53, 1, 3, 6, 51, 54), builds packets layer by layer (Ethernet → IPv4 → UDP → DHCP), and manages an IP pool with leases and renewals. A simple switch with trusted/untrusted ports connects the clients and servers.

The simulator runs three scenarios: normal DORA, DHCP Starvation, and Rogue DHCP Server. It also implements the defenses against them: DHCP Snooping, Port Security, and DHCP Rate Limiting. Scenarios are set through a JSON/TOML config file, and results are shown in the console as a packet list with per-packet details.

## Requirements

- C++17 compatible compiler (GCC 9+ / Clang 10+ / MSVC 2019+)
- CMake 3.16 or newer
- A JSON or TOML parsing library for the config loader (e.g. [nlohmann/json](https://github.com/nlohmann/json) or [toml++](https://github.com/marzer/tomlplusplus))
- [Google Benchmark](https://github.com/google/benchmark) (only needed to run the benchmarks)
- `perf` (Linux only, only needed for profiling)
- Git
