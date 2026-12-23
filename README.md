# NileGuard Campus 🛡️

**A secure and redundant campus LAN, built step by step in Cisco Packet Tracer.**

> مشروع نهاية كورس شبكات الحاسب (CCNA oriented): شبكة جامعة صغيرة بأقسام معزولة (VLANs)، وروابط احتياطية (STP)، وراوتر وفرع بعيد، وإدارة آمنة بـ SSH. بنيناها على 6 نسخ، وكل نسخة محفوظة.

---

## Overview

NileGuard Campus connects three departments (Admin, Students, Servers) over a multi-switch network with redundant links. The design is built in six versions. Each version adds one feature from the course and is kept as a separate Packet Tracer file, so the progress is easy to follow and compare.

**What the network demonstrates**

- Traffic separation between departments with **VLANs**
- Switch-to-switch **802.1Q trunking**
- Loop prevention and automatic recovery with **STP** (DS1 is the root, DS2-Backup is the secondary root)
- **Inter-VLAN routing** on a router using subinterfaces
- A remote branch connected through a second router with **static routes**
- Secure management: **SSH v2**, local usernames, `enable secret`, a dedicated management VLAN
- Unused ports **shut down and parked** in an isolated VLAN

## Topology

```
PC19, PC20 ── Branch Switch ── R2 ══ 10.10.10.0/30 ══ R1
                                                       │  trunk (802.1Q, subinterfaces)
                          DS2-Backup ───────────────── DS1  (STP root)
                           │    │    │                 │    │    │
                           └────┼────┼─────────────────┘    │    │
                                S1   S2   S3  (each access switch connects to DS1 and DS2)
```

- **DS1 / DS2-Backup:** distribution switches. DS1 is the STP root, DS2-Backup is the standby root.
- **S1, S2, S3:** access switches. Every access switch has hosts from all three VLANs, so each VLAN spans all three switches.
- **R1:** inter-VLAN router (`Gi0/0/0.10`, `.20`, `.30`) and the WAN link to R2.
- **R2:** branch router with static routes back to the campus.

## VLAN and IP plan

| VLAN | Name | Network | Gateway (R1) |
|---|---|---|---|
| 10 | Admin | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Students | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |
| 99 | Management | 192.168.99.0/24 | none |
| 999 | Parking | unused ports (shut down) | none |

| Link | Network |
|---|---|
| R1 ↔ R2 (WAN) | 10.10.10.0/30 (R1 `.1`, R2 `.2`) |
| Branch LAN | 192.168.40.0/24 (R2 `.1`) |

**Management addresses (VLAN 99):** DS1 `192.168.99.11`, DS2-Backup `192.168.99.12`, S1 `192.168.99.21`, S2 `192.168.99.22`, S3 `192.168.99.23`, Admin-PC `192.168.99.100`.

## Versions

| Version | What it adds |
|---|---|
| **v1** | Flat network: one switch, everything in VLAN 1 |
| **v2** | VLANs, access ports, trunks between switches |
| **v3** | STP: DS1 as root, DS2-Backup as secondary root |
| **v4** | Router R1 and inter-VLAN routing with subinterfaces |
| **v5** | Branch router R2 and static routes |
| **v6** | Hardening: SSH, management SVIs, unused ports parked in VLAN 999 |

Older versions are never overwritten. See the [`versions/`](versions/) folder.

## Repository structure

```
.
├── README.md
├── docs/
│   ├── NileGuard_Report.pdf
│   └── NileGuard_Report.md
└── versions/
    ├── NileGuard_v1.pkt
    ├── NileGuard_v2.pkt
    ├── NileGuard_v3.pkt
    ├── NileGuard_v4.pkt
    ├── NileGuard_v5.pkt
    └── NileGuard_v6.pkt
```

## How to use

1. Install **Cisco Packet Tracer** and open the version you want from `versions/`.
2. Wait about 30 seconds after opening so STP settles (link lights turn green).
3. To manage a switch, use **Admin-PC** (VLAN 99, `192.168.99.100`):
   ```
   ssh -l <username> 192.168.99.21
   ```
   Telnet is disabled on purpose. The lab credentials are listed in the project report and are for the simulation only.
4. Useful commands:
   ```
   show vlan brief
   show interfaces trunk
   show interfaces status
   show spanning-tree
   show mac address-table dynamic
   show ip route
   ```

## Demo scenarios

| Scenario | What to do | What to expect |
|---|---|---|
| **Cable cut** | Run `ping -t` between two PCs, then `shutdown` the root port on an access switch | A few lost packets, then STP opens the standby link and the ping continues |
| **Unknown guest** | Plug a laptop into an unused port | The port is shut down in VLAN 999, so there is no connectivity |
| **Back door** | Try `telnet` and `ssh` to a switch | Telnet is rejected, SSH with a valid username works |

## Tests we ran

- Ping inside a VLAN across two switches succeeds (trunk works).
- Ping between VLANs fails before the router and succeeds after it (TTL 127 shows the packet crossed the router).
- The branch (`192.168.40.0/24`) reaches all three departments (TTL 126, two routers).
- SSH works on all five switches, Telnet is rejected.
- DS1 is the root bridge for VLANs 1, 10, 20, 30 and 99.

## Known limitations

- R1 connects to DS1 with a single link. If DS1 fails, inter-VLAN routing and the branch stop, even though traffic inside each VLAN keeps working through DS2-Backup. A first-hop redundancy protocol would solve this, and it is outside the course scope.
- Ports used by devices are not restricted (no port security).
- A switch with a lower STP priority than DS1 could take over the root role. Root Guard and BPDU Guard are not covered in the course.

## Team

| Name | Role |
|---|---|
| Mohamed Taha 1_ | Project lead / topology |
| Mohamed Adel  2_ | VLANs and trunking |
| Mahmoud Desouky 3_ | STP and redundancy |
| Soad 4_ | Routing and branch |
| _Name 5_ | Security |
| Mohamed Taha 6_ | Testing |
| Mohamed Taha 7_ | Documentation |
| Mohamed Taha 8_ | Branding and presentation |

_Course: Computer Networks (CCNA oriented). Instructor: ____. Academic year: ____._

## Notes

This is a course project built in a simulator. The credentials and addresses are for the lab only and should never be reused on a real network.
