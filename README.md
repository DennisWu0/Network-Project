<p align="center">
    <img width="1672" height="941" alt="企業網路基礎架構 VPN 前後對比" src="https://github.com/user-attachments/assets/723ff502-1f64-4d87-80f0-2fe12b7124e6" />
</p>

# Enterprise Network Infrastructure Lab

This two-part lab builds a network for a small or medium-sized enterprise (SME) designed for around 150 to 300 employees. A three-tier network spanning three buildings, with Layer 3 switches at the core and distribution layers. A firewall separates the internal network from a DMZ that hosts DNS, DHCP, web, and mail servers, while eBGP handles routing at the external network. Redundant links help keep traffic moving, and the layered design leaves room to easily scale.

- Project 1: Enterprise LAN ( Cisco Packet Tracer 8.2.2 ): A three-tier office network with a firewall, a DMZ, and an eBGP edge. Redundant links help keep traffic moving, and the layered design leaves room to grow.
- Project 2: Site-to-Site VPN ( GNS3 + FortiGate ): FortiGate firewalls connect the XinZhu and GaoXiong sites over an encrypted IKEv2 IPsec VPN, including a CA server instead of using PSK.

`VLAN/VTP` · `Rapid PVST+` · `EtherChannel` · `HSRP` · `OSPF` · `eBGP` · `Cisco` · `FortiGate` · `IPsec`

**Contents:** [Highlights](#key-highlights) · [Topology](#topology) · [Addressing](#devices-and-addressing) · [Structure](#repository-structure) · [Setup](#setup) · [How it works](#how-it-works) · [Verification](#verification) · [Troubleshooting](#troubleshooting) · [Limitations](#limitations-and-future-work)


## Key highlights

1. Scalability and Stability
*The scalable network (Three-Tier Architecture) is designed to keep running when a link or a core device fails.*

- **Built in layers:** Planned from the server room upward, following the OSI model, then repeated for each building from A to C.
- **Organized traffic:** Separate VLANs for management, users, Building C, servers, and voice, plus an unused "blackhole" VLAN. Uses VTP, 802.1Q trunks, and SVIs for inter-VLAN routing.
- **Backup paths:** HSRP provides a standby gateway, LACP EtherChannel combines links, and Rapid PVST+ prevents loops. A floating static route on the firewall takes over if the primary route is withdrawn.

2. Security and Site-to-Site Connectivity
*Public services are published in DMZ field, which is kept apart from the office network, and traffic between sites is encrypted by using a site-to-site VPN.*

- **Protected entry point:** The DMZ web server is published through Firewall (Fortigate) NAT, allowing only HTTP and HTTPS from outside.
- **WAN Simulation:** Cisco routers, BGP, and FortiGate firewalls simulate the link between locations.
- **Encrypted tunnel:** IKEv2 IPsec VPN with a pre-shared key, DH Group 14, and Perfect Forward Secrecy.

3. Planned: Stronger VPN Authentication with PKI
*Next, each firewall will prove its identity with a CA instead of a PSK.*

- **Private CA:** Set up a certificate authority using OpenSSL.
- **Certificate requests:** Generate a private key and certificate signing request (CSR) on each FortiGate.
- **Verified identity:** Have the CA issue X.509 certificates so the firewalls can trust and verify each other.
- **Upgrade:** Replace the current pre-shared key (PSK) with certificate-based authentication.

### Build method

| Order | OSI layer | Step | Why it comes here |
| --- | --- | --- | --- |
| 1 | L1 | Cabling and interface status | Nothing above works on a down link |
| 2 | L2 | VLANs | Define the segments |
| 3 | L2 | Trunks | Carry VLANs and VTP advertisements between switches |
| 4 | L2 | VTP | Distribute the VLAN database over the trunks |
| 5 | L2 | STP | Set the root bridges and block loops |
| 6 | L2 | EtherChannel | Bundle parallel links |
| 7 | L3 | SVIs | Give each VLAN a routed interface |
| 8 | L3 | HSRP | Provide a redundant default gateway |
| 9 | L3 | Routing (OSPF, static, BGP) | Connect networks to each other |

**Workflow diagram:** _to be added_

<!-- TODO: workflow diagram -->

## Topology

### Project One: Enterprise LAN (Packet Tracer)

<img width="1307" height="633" alt="image" src="https://github.com/user-attachments/assets/697e29cb-d8f3-4ea4-b1ce-a4a71e3bacf5" />



### Project Two: Site-to-site VPN (GNS3)



<img width="1896" height="957" alt="image" src="https://github.com/user-attachments/assets/9e65fe92-3977-4728-a99a-9fe270b8af14" />


## Devices and addressing

### VLANs

| VLAN | Name | Subnet | HSRP virtual IP | SVI IPs | Planned active gateway |
| --- | --- | --- | --- | --- | --- |
| 10 | MGT | 192.168.10.0/24 | 192.168.10.1 | .2 / .3 | DIST1 |
| 20 | USERS | 10.10.0.0/16 | 10.10.0.1 | .2 / .3 | DIST1 |
| 50 | BUILDING-C | 10.20.0.0/16 | 10.20.0.1 | .2 / .3 | Third distribution switch, separate branch [TODO: confirm name and IPs] |
| 90 | SERVERS | 10.11.11.32/27 | 10.11.11.33 | .34 / .35 | DIST2 |
| 70 | VOICE | [TODO: voice subnet] | None | None | None |
| 199 | BLACKHOLE | None | None | None | None |

### Core, firewall and DMZ

| Link or device | Addressing |
| --- | --- |
| Distribution to Core | One /30 per link from 10.30.10.0/24. Core takes the lower host IP |
| ASA `Gi1/1` (inside1) to Core1 | ASA 10.255.254.1/30, Core .2 |
| ASA `Gi1/2` (inside2) to Core2 | ASA 10.255.254.5/30, Core .6 |
| ASA `Gi1/3` (DMZ) | 172.16.100.1/24 |
| DMZ web server | 172.16.100.10 |
| ASA `Gi1/4` (outside) | `<FW_WAN_IP>`/30 |
| OSPF router IDs | Core example 1.1.1.1, distribution example 11.11.11.11 (unique per device) |

### eBGP edge

| Router | ASN | Neighbors |
| --- | --- | --- |
| R0 | 65000 | R1. Also the firewall's next hop |
| R1 | 65001 | R0, R2 |
| R2 | 65002 | R1, R3 |
| R3 | 65003 | R2. Advertises `<EXTERNAL_SERVER_NET>`/24 |

WAN addresses are shown as placeholders.

### VPN sites

| Item | XinZhu | GaoXiong |
| --- | --- | --- |
| `port1` (WAN) | `<XZ_WAN_IP>`/30 | `<GX_WAN_IP>`/30 |
| Default gateway | `<XZ_WAN_GW>` | `<GX_WAN_GW>` |
| `port2` (LAN) | 10.10.10.1/24 | 10.20.20.1/24 |
| Test host (Alpine Linux) | 10.10.10.10 | 10.20.20.10 |
| Tunnel interface | `VLAN10-GX-VPN` | `VLAN20-XZ-VPN` |

## Repository structure

```text
Projects/
├── README.md
├── Project_One/
│   ├── BGP-validation/
│   ├── dmz-security/
│   ├── end-to-end-connectivity/
│   ├── firewall-infrastructure-testing/
│   ├── l2-switching-testing/
│   ├── l3-routing-testing/
│   └── physical-infrastructure-testing/
└── Project_Two/
    ├── ping-status/
    ├── tunnel-status/
    └── wan-connection/
```

[TODO: add the paths of the configuration files and lab files]

## Prerequisites

- Cisco Packet Tracer 8.2.2 (Project One). Firewall: simulated Cisco ASA 5506-X.
- GNS3 [TODO: version], Cisco router image [TODO], FortiGate-VM [TODO: FortiOS version and license type], Alpine Linux hosts.
- Basic knowledge of Cisco IOS, ASA and FortiOS CLI.

## Setup

Only key excerpts appear here. Replace every `<PLACEHOLDER>` with your own lab value.

### Project One

#### 1. VLANs, trunks and VTP

The core switches act as VTP servers, so VLANs are defined once. Distribution switches are clients and receive the database over trunks.

```text
vtp domain company-internal
vtp mode client
vtp password <VTP_PASSWORD>
vtp version 2
```

[TODO: add the VTP server and trunk configuration, or link to the file]

#### 2. STP and EtherChannel

Root roles are split between two distribution switches, so each one forwards for part of the VLANs and backs up the other.

```text
spanning-tree mode rapid-pvst

! Distribution switch A
spanning-tree vlan 20,70 root primary
spanning-tree vlan 10,90 root secondary

! Distribution switch B
spanning-tree vlan 10,90 root primary
spanning-tree vlan 20,70 root secondary
```

[TODO: state which switch is A and which is B]

EtherChannel uses `Gi1/0/6-8` on the core to add bandwidth and survive a member link failure. [TODO: add the configuration and confirm LACP mode]

#### 3. SVIs and HSRP

Hosts use the virtual IP as their gateway, so it stays the same if a distribution switch fails.

```text
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 standby 1 ip 192.168.10.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
```

> **Note:** every priority is currently 100, so the higher interface IP normally wins the election. Raise the priority on the intended active switch, matching the STP root for that VLAN.

#### 4. OSPF (single area, point-to-point)

Each uplink is a routed port with its own /30. `passive-interface default` stops OSPF hellos on every interface that is not explicitly enabled. For a new switch, only the IPs and router ID change.

```text
ip routing

interface GigabitEthernet1/0/1
 description TO-CORE1
 no switchport
 ip address 10.30.10.2 255.255.255.252
 ip ospf network point-to-point

router ospf 1
 router-id 11.11.11.11
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 network 10.30.10.0 0.0.0.255 area 0
```

> **Note:** the core side should also use `ip ospf network point-to-point`. To advertise a core loopback, add a matching statement such as `network 1.1.1.1 0.0.0.0 area 0`.

#### 5. Firewall, NAT and DMZ

The ASA separates three trust levels: inside (100), DMZ (50) and outside (0).

```text
access-list OUTSIDEIN extended permit tcp any host 172.16.100.10 eq 80
access-list OUTSIDEIN extended permit tcp any host 172.16.100.10 eq 443
access-list OUTSIDEIN extended deny ip any any
access-group OUTSIDEIN in interface outside
```

Internal networks use dynamic PAT and the web server uses static NAT. A network object holds only one `nat` statement, so `inside1` and `inside2` need separate objects.

[TODO: link the corrected NAT configuration and the added DMZ route and ACL]

#### 6. eBGP edge

Each router sits in its own AS to model separate providers.

```text
router bgp 65001
 neighbor <R0_PEER_IP> remote-as 65000
 neighbor <R2_PEER_IP> remote-as 65002
```

R3's default route uses `ip route` (not `ip routing`).

### Project Two

#### 1. Interfaces and default route

Configure `port1` and `port2` as listed above, then point a default route out of `port1` so the peers can reach each other.

#### 2. IPsec Phase 1 and Phase 2

Phase 1 authenticates the peers and protects negotiation. Phase 2 protects LAN traffic. GaoXiong is shown; XinZhu mirrors it with its own names, peer IP and subnets.

```text
config vpn ipsec phase1-interface
    edit VLAN20-XZ-VPN
        set interface port1
        set ike-version 2
        set remote-gw <XZ_WAN_IP>
        set proposal des-sha256
        set dhgrp 14
        set psksecret <PRE_SHARED_KEY>
        set nattraversal enable
    next
end

config vpn ipsec phase2-interface
    edit VLAN20-XZ-VPN-P2
        set phase1name VLAN20-XZ-VPN
        set proposal des-sha256
        set pfs enable
        set dhgrp 14
        set src-subnet 10.20.20.0 255.255.255.0
        set dst-subnet 10.10.10.0 255.255.255.0
    next
end
```

#### 3. Route and firewall policies

- A static route sends the remote LAN into the tunnel interface.
- Two policies allow LAN to VPN and VPN to LAN. NAT is disabled so original source addresses match the Phase 2 selectors.

## How it works

- **Gateway failover.** HSRP peers share a virtual IP. When the active switch fails, the standby takes over.
- **Floating static routes.** The ASA prefers Core1 (distance 1). The Core2 route (distance 20) is installed only when the primary route is withdrawn, such as on an interface failure.
- **Route-based VPN.** FortiGate creates a virtual interface per tunnel. Routing selects it, policies permit the traffic, and Phase 2 selectors define what is encrypted.

## Verification

✅ recorded as passed · ⚠️ needs a retest or more evidence

### Project One

| Test | Command or method | Expected result | Status | Evidence |
| --- | --- | --- | --- | --- |
| Interfaces | `show ip interface brief`, `show interfaces status` | Up or connected | ✅ | [Physical](Project_One/physical-infrastructure-testing/) |
| VLAN and VTP | `show vlan brief`, `show vtp status` | All VLANs, correct domain | ✅ | [L2](Project_One/l2-switching-testing/) |
| Trunk and EtherChannel | `show interfaces trunk`, `show etherchannel summary` | Trunking, members bundled | ✅ | [L2](Project_One/l2-switching-testing/) |
| STP (Building A) | `show spanning-tree vlan 10` / `20` | Correct root and port roles | ✅ | [L2](Project_One/l2-switching-testing/) |
| OSPF neighbors | `show ip ospf neighbor` | FULL | ✅ | [L3](Project_One/l3-routing-testing/) |
| Default route | `show ip route 0.0.0.0` | Correct next hop | ✅ | [L3](Project_One/l3-routing-testing/) |
| Loopbacks | `show ip route` | Remote loopbacks present | ⚠️ | [L3](Project_One/l3-routing-testing/) |
| Inter-VLAN routing | Client-to-client ping | Success | ⚠️ | [L3](Project_One/l3-routing-testing/) |
| ASA interfaces and routes | `show interface ip brief`, `show route` | Up, routes present | ✅ | [Firewall](Project_One/firewall-infrastructure-testing/) |
| Transit and DMZ gateway | Ping ASA IPs | Success | ✅ | [Firewall](Project_One/firewall-infrastructure-testing/) |
| NAT | `show nat`, `show xlate` | Translations present | ✅ | [DMZ](Project_One/dmz-security/) |
| Web service | Browser, HTTP and HTTPS | Page loads | ✅ | [DMZ](Project_One/dmz-security/) |
| Outside to inside | Ping from external server | Denied | ✅ | [End-to-end](Project_One/end-to-end-connectivity/) |
| DMZ to inside | Ping from DMZ server | Denied | ✅ | [End-to-end](Project_One/end-to-end-connectivity/) |
| Users to servers and DMZ | Ping, HTTP and HTTPS | Allowed | ✅ | [End-to-end](Project_One/end-to-end-connectivity/) |
| BGP peers and routes | `show ip bgp summary`, `show ip bgp`, `show ip route bgp` | Established, correct AS path | ✅ | [BGP](Project_One/BGP-validation/) |
| BGP alternate path | `show ip bgp` | Second path available | ⚠️ | The R0 to R3 chain has only one path |
| HSRP failover | `show standby brief`, then shut the active SVI | Standby takes over | ⚠️ | [TODO: run and capture] |

### Project Two

| Test | Command or method | Expected result | Evidence |
| --- | --- | --- | --- |
| WAN reachability | `execute ping-options source <LOCAL_WAN_IP>`, then `execute ping <PEER_WAN_IP>` | Replies both ways | [WAN](Project_Two/wan-connection/) |
| Tunnel status | `get vpn ipsec tunnel summary` | Tunnel up | [Tunnel](Project_Two/tunnel-status/) |
| IKE and IPsec SAs | `diagnose vpn ike gateway list`, `diagnose vpn tunnel list` | SAs established | [Tunnel](Project_Two/tunnel-status/) |
| LAN to LAN | `ping 10.20.20.10` and `ping 10.10.10.10` | Replies both ways | [Ping](Project_Two/ping-status/) |

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Switch does not receive the VLAN database | No trunk to the VTP server | Configure the trunk, then check `show vtp status` |
| Backup route missing from `show route` | Expected: a floating route stays hidden while the primary is up | Shut the primary interface and check again |
| VPN features too limited in Packet Tracer | Simulator limitation | Move the VPN work to GNS3 |
| GNS3 VPCS could not ping as needed | VPCS limitations | Use Alpine Linux hosts |

## Limitations and future work

### Current limitations

- **Weak encryption:** the VPN uses DES, which is not suitable for production.
- **Shared-secret authentication:** the VPN relies on a pre-shared key.
- **HSRP:** priorities are not yet aligned with STP roots.
- **Access layer:** no EtherChannel on access switches.
- **BGP:** a single chain with no redundant path.
- **OSPF:** no route summarization. A single-area design needs a multi-area plan before summarizing between areas.
- **VTP:** a switch with a higher revision number can overwrite the VLAN database. Reset the revision before adding switches.

### Next phase: certificate-based VPN (planned)

1. Check that the FortiGate license supports strong encryption (`get system status`). Evaluation licenses are limited to low encryption.
2. Build a private root CA server with OpenSSL.
3. Generate a private key and CSR on each FortiGate, so private keys never leave the device.
4. Sign the CSRs and import the CA and device certificates.
5. Change Phase 1 to certificate authentication with peer identity verification.
6. Move both phases to AES-256, set the Phase 2 lifetime to 3600 seconds and choose a Phase 1 lifetime.
7. Document enrollment and renewal, then repeat all VPN tests.

## Security note

Passwords, keys and WAN addresses are replaced with placeholders in this README. Never commit private keys, CA keys, passwords or unsanitized configuration backups.
