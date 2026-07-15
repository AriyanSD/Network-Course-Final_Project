# Network Course — Final Project

A Cisco Packet Tracer network simulation built as the final project for a Computer Networks course. The topology models an enterprise-style network: two VLAN-segmented LAN sites connected across a multi-router OSPF backbone, with DHCP, NAT-based internet access, policy-based static routing, and layer-2 security.

## Repository Contents

| File | Description |
|------|-------------|
| `FInal_Project.pkt` | The Packet Tracer project file (open with Cisco Packet Tracer) |
| `Commadns.txt` | The CLI commands used to configure the devices, grouped by feature |
| `Router*_running-config.txt` | Exported running configs of the routers |
| `Switch*_running-config.txt` | Exported running configs of the switches |

## Topology Overview

- **Backbone:** ~12 routers interconnected with point-to-point `/30` links in the `10.0.x.x` range, all running **OSPF (process 1, area 0)** with **MD5 authentication** on every link.
- **Left site:** VLANs 10 & 20, served by Router 1 via router-on-a-stick (dot1Q subinterfaces on `Fa0/0`).
- **Right site:** VLANs 30 & 40, served by Router 11 via dot1Q subinterfaces on `Eth1/0`.
- **Internet edge:** Router 7 provides NAT overload toward the outside link (`10.0.13.x`) and injects a default route into OSPF (`default-information originate`).

## VLAN & Addressing Plan

The `172.16.0.0/16` block is split into four `/18` subnets, one per VLAN:

| VLAN | Subnet | Gateway | Served by |
|------|--------|---------|-----------|
| 10 | `172.16.0.0/18` | `172.16.0.1` | Router 1 |
| 20 | `172.16.64.0/18` | `172.16.64.1` | Router 1 |
| 30 | `172.16.128.0/18` | `172.16.128.1` | Router 11 |
| 40 | `172.16.192.0/18` | `172.16.192.1` | Router 11 |

A DNS server lives at `172.20.0.2` (behind Router 5, network `172.20.0.0/16`) and is handed out to all DHCP clients.

## Features Implemented

### Layer 2
- **VLANs** 10/20 (left site) and 30/40 (right site) with access and 802.1Q trunk ports (`switchport trunk allowed vlan ...`).
- **Spanning Tree (PVST):** root bridges pinned per site — one switch set to priority `4096` for VLANs 10–20, another for VLANs 30–40.
- **Port security** on client-facing ports with sticky MAC learning, demonstrating all three violation modes:
  - `shutdown` (Switch 0), `restrict` (Switch 1), `protect` (Switch 4).

### Layer 3
- **Router-on-a-stick** inter-VLAN routing with dot1Q subinterfaces at both sites.
- **OSPF area 0** across the entire backbone, advertising `10.0.0.0/8` and `172.16.0.0/16`, secured with MD5 (`message-digest-key`).
- **Static routes** for `172.16.192.0/24` (VLAN 40) configured hop-by-hop on the backbone routers, forcing VLAN 40 traffic along a specific path that overrides OSPF's choice.
- **Default route propagation:** Router 7 holds `ip route 0.0.0.0 0.0.0.0 10.0.13.2` and redistributes it via `default-information originate`.

### Services & Security
- **DHCP** pools on Router 1 (VLAN 10/20) and Router 11 (VLAN 30/40), each with default gateway and DNS options.
- **NAT overload (PAT)** on Router 7: ACL 101 permits only the VLAN 30 subnet (`172.16.128.0/18`) to reach the internet; all other traffic is denied at the edge.
- **SSH management access** (SSHv2, RSA 2048, local login, `transport input ssh` on VTY lines) configured on Router 5.

## How to Open

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (version 8.x recommended).
2. Open `FInal_Project.pkt`.
3. Use `Commadns.txt` as a reference for how each feature was configured, or inspect the exported `*_running-config.txt` files directly.

## Verification Ideas

Inside Packet Tracer you can check:

- `show ip route ospf` — OSPF-learned routes and the propagated default route.
- `show ip nat translations` on the edge router — active PAT entries (only VLAN 30 hosts should appear).
- `show port-security interface fa0/3` — sticky MACs and violation-mode behavior.
- `show spanning-tree` — confirm the intended root bridge per VLAN group.
- DHCP: set a PC to DHCP and confirm it receives an address, gateway, and DNS from its VLAN's pool.

## Author

Ariyan Saadatmand
