# DHCP-lab

A C++ simulator for the DHCP protocol and its security.

It models the DORA exchange (Discover, Offer, Request, Acknowledge) with the core DHCP options (53, 1, 3, 6, 51, 54), builds packets layer by layer (Ethernet → IPv4 → UDP → DHCP), and manages an IP pool with leases and renewals. A simple switch with trusted/untrusted ports connects the clients and servers.

The simulator runs three scenarios: normal DORA, DHCP Starvation, and Rogue DHCP Server. It also implements defenses against them: DHCP Snooping, Port Security, and DHCP Rate Limiting. Users can customize network simulation settings through a configuration dialog, and results are shown in the console as a packet list with per-packet details.

## Simulation Configuration

The project provides a configuration dialog that allows users to customize the network simulation settings.

Users can modify the following settings:

### Network Settings
- Network Base
- Subnet Mask
- Server IP Address
- Gateway IP Address
- DNS Server
- Attacker IP Address

### DHCP Settings
- DHCP Pool Start
- DHCP Pool Size
- Lease Time
- Number of Clients
- Client IP Addresses

After clicking Apply Configuration, the simulator updates the configuration values, resets the IP pool, and clears the previous packet results.

## Requirements

- C++17 compatible compiler.
- CMake 3.16 or newer.
- Qt6 Widgets.
- Git.

## Project Objectives

- Understand how the DHCP protocol works.
- Simulate automatic IP address allocation.
- Demonstrate common DHCP attacks.
- Understand DHCP security mechanisms.
- Practice network configuration and packet analysis.
