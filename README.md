# FortiGate Firewall Lab — LAN/DMZ Segmentation

A hands-on lab demonstrating Zero Trust network segmentation using a single FortiGate firewall to separate a trusted LAN zone from a restricted DMZ zone. Built entirely in VMware Workstation with FortiGate-VM, a Windows Server 2022 LAN client, and an Ubuntu Server DMZ host.

**Prepared by:** Kubra Juhar Aman
**Date:** July 2026

---

## 1. Objective

This lab demonstrates a segmented network design using a single FortiGate firewall to separate an internal LAN zone from a DMZ zone. The goal was to configure interface addressing, DHCP, firewall policies, and a Virtual IP (VIP) for inbound publishing, then validate the design with real connectivity tests — applying least-privilege access control between zones.

## 2. Lab Environment

| Component | Role | Details |
|---|---|---|
| FortiGate-VM | Firewall | 3 interfaces: port1 (WAN), port2 (LAN), port3 (DMZ) |
| Windows Server 2022 | LAN client | 10.0.10.0/24, DHCP-assigned |
| Ubuntu Server (64-bit) | DMZ web server | 10.0.20.0/24, static IP |
| Hypervisor | VMware Workstation | Custom VMnets used to wire zones together |

## 3. Network Architecture

The design uses three logical zones behind a single FortiGate: the WAN (internet-facing), the LAN (trusted internal clients), and the DMZ (a restricted zone hosting a publicly-reachable service). Traffic between LAN and DMZ is explicitly controlled by policy, and **no DMZ-to-LAN path exists**, enforcing one-way trust — a core Zero Trust principle applied at the network layer.

![Final lab network topology](images/figure-01-topology.png)
*Figure 1 — Final lab network topology: ISP → FortiGate (port1/2/3) → LAN Zone / DMZ Zone*

## 4. Configuration Summary

### 4.1 Interface Addressing and DHCP

| Interface | Zone | Subnet / Address |
|---|---|---|
| port1 | WAN | 192.168.11.132/24 |
| port2 | LAN | 10.0.10.0/24 (gateway 10.0.10.1) |
| port3 | DMZ | 10.0.20.0/24 (gateway 10.0.20.1) |

- **port2 (LAN):** static IP 10.0.10.1/24, DHCP scope 10.0.10.100–200 for LAN clients
- **port3 (DMZ):** static IP 10.0.20.1/24
- The DMZ web server was assigned a static IP (10.0.20.10) directly on the Ubuntu host rather than via DHCP — standard practice for servers.

### 4.2 Firewall Policies

Four policies govern traffic between zones, configured with least-privilege intent:

| Policy | Source | Destination | Service | NAT |
|---|---|---|---|---|
| LAN → DMZ | LAN_SUBNET | DMZ_WEBSERVER | HTTP, HTTPS, PING | Off |
| LAN → WAN | LAN_SUBNET | all | ALL | On (outgoing interface) |
| WAN → DMZ | all | VIP | HTTP, HTTPS | Off (VIP handles NAT) |
| Implicit Deny | all | all | ALL | — |

![Firewall policy table](images/figure-02-firewall-policies.png)
*Figure 2 — Firewall Policy table: LAN→DMZ, LAN→WAN, WAN→DMZ, and the implicit deny*

> **Note:** No DMZ → LAN or DMZ → WAN policy was created, so both directions fall through to the implicit deny. This is intentional and is the isolation behavior validated in Section 5.

### 4.3 Virtual IP (Inbound Publishing)

A static NAT Virtual IP was created to publish the DMZ web server to the WAN side, mapping the FortiGate's public-facing address and port 8080 to the web server's internal address on port 80.

![Virtual IP configuration](images/figure-03-virtual-ip.png)
*Figure 3 — Virtual IP: 192.168.11.132:8080 mapped to 10.0.20.10:80*

## 5. Testing and Validation

Connectivity was validated at each stage of the build using ping and interface diagnostics, both from the FortiGate CLI and from within each VM.

### 5.1 FortiGate CLI Diagnostics

Direct pings from the FortiGate CLI confirmed both gateway interfaces (10.0.10.1 and 10.0.20.1) were reachable and that WAN connectivity (8.8.8.8) was functioning before testing inter-VM traffic.

![FortiGate CLI diagnostics](images/figure-04-cli-diagnostics.png)
*Figure 4 — FortiGate CLI: successful pings to 8.8.8.8, port2 gateway, and port3 gateway*

### 5.2 Troubleshooting: VMware Network Adapter Mapping

During initial testing, DMZ interfaces showed as reachable from FortiGate itself but not from other VMs. Inspection of the FortiGate VM's network adapters in VMware Workstation revealed several adapters set to "Bridged (Automatic)" instead of the custom VMnets used by the LAN and DMZ segments — correcting this mapping resolved the link-layer connectivity issue.

![VMware adapter mapping fix](images/figure-05-vmware-adapter-fix.png)
*Figure 5 — VMware Workstation network adapter settings, showing the bridged/VMnet mismatch that was corrected*

### 5.3 Troubleshooting: Ubuntu Static IP Configuration

The Ubuntu DMZ server initially had no IPv4 address bound to its interface, causing all inbound tests to fail with "Destination host unreachable." After resolving a conflicting netplan/NetworkManager profile and assigning a static address via `nmcli`, the interface came up correctly.

![Ubuntu static IP binding](images/figure-06-ubuntu-static-ip.png)
*Figure 6 — Ubuntu: static IP 10.0.20.10/24 successfully bound to ens33 via NetworkManager*

### 5.4 End-to-End Connectivity Tests

With addressing and adapter mappings corrected, the full set of designed paths was tested from both VMs.

**From Ubuntu (DMZ):**
- Ping to gateway 10.0.20.1 — succeeded (0% loss)
- Ping to 8.8.8.8 (internet) — failed as expected: no DMZ→WAN policy exists
- Ping to 10.0.10.50 (LAN client) — failed as expected: no DMZ→LAN policy exists, confirming isolation

![Ubuntu DMZ connectivity tests](images/figure-07-dmz-tests.png)
*Figure 7 — Ubuntu: gateway reachable; WAN and LAN correctly blocked by policy*

**From Windows Server (LAN):**
- Ping to 8.8.8.8 (internet) — succeeded via LAN→WAN policy and NAT
- Ping to 10.0.20.10 (DMZ web server) — succeeded via LAN→DMZ policy (TTL=63, confirming one routed hop through FortiGate)

![LAN to DMZ ping success](images/figure-08-lan-to-dmz-ping.png)
*Figure 8 — Windows Server: successful ping to DMZ server after LAN→DMZ policy validation*

![Full LAN test sequence](images/figure-09-lan-full-test.png)
*Figure 9 — Windows Server: full test sequence, WAN and DMZ reachability confirmed*

### 5.5 Final Validation Summary

| Path | Expected | Result |
|---|---|---|
| LAN → WAN | Allowed | Pass — internet reachable, NAT confirmed |
| LAN → DMZ | Allowed | Pass — web server reachable on ping/HTTP/HTTPS |
| WAN → DMZ (VIP:8080) | Allowed | Pass — VIP hit count confirms translation occurred |
| DMZ → LAN | Blocked | Pass — 100% loss, implicit deny enforced |
| DMZ → WAN | Blocked | Pass — 100% loss, no policy exists (by design) |

![Validation summary](images/figure-10-validation-summary.png)

### 5.6 Asset Visibility

FortiGate's Security Fabric Asset Identity Center initially showed only the Windows LAN client, since device fingerprinting relies heavily on DHCP traffic and the Ubuntu DMZ server uses a static IP. Static-IP hosts are not automatically visible to passive asset-discovery features that key off DHCP traffic. After the DMZ interface was confirmed active, both hosts appeared in the inventory.

![Asset Identity Center before DMZ confirmation](images/figure-11-asset-identity-before.png)

![Asset Identity Center after DMZ confirmation](images/figure-12-asset-identity-after.png)

---

## Key Takeaways

- **Least privilege by default:** only the LAN→DMZ, LAN→WAN, and WAN→DMZ(VIP) paths were explicitly allowed; every other path falls to the implicit deny — no DMZ→LAN or DMZ→WAN rule was ever created.
- **One-way trust enforcement:** the DMZ can be reached from LAN, but cannot reach LAN or WAN, containing a compromised DMZ host.
- **Inbound publishing via VIP/NAT:** the DMZ web server is exposed externally without giving WAN direct routability into the internal address space.
- **Static-IP asset visibility gap:** a practical reminder that fingerprinting/inventory tools tuned for DHCP can under-report statically addressed infrastructure — relevant to asset-management and compliance conversations in presales.

## Tools Used

FortiGate-VM (FortiOS), VMware Workstation, Windows Server 2022, Ubuntu Server, FortiGate CLI, `nmcli`/NetworkManager

---

*Part of a broader hands-on lab portfolio — see [FortiGate VM Lab (WAN/LAN/DMZ)](#) and [Secure VPC NAT Gateway on AWS](#) for related work.*
