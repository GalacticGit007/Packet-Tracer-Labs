# OSPF Single-Area Multi-Site WAN Lab (Cisco Packet Tracer)

A three-site company network (HQ + two branches) running single-area OSPF with redundant paths, a default route to a simulated ISP, NAT/PAT, DHCP and OSPF MD5 authentication. The branch routers form a triangle with HQ, so traffic reroutes automatically if any one WAN link fails.

> Status: configs and test plan are ready. Fill in the **Results** sections with your own screenshots and observations after running the lab.

## Business scenario

A small company has a headquarters (servers + internet access) and two branch offices. Management wants:

- Branches to reach HQ servers and each other
- Internet access for everyone through one HQ connection
- No single WAN link failure to cut a site off
- Routing updates that can't be spoofed by rogue devices

## Technologies demonstrated

OSPF (Area 0) · Router IDs · Passive interfaces · OSPF MD5 authentication · Default route origination (`default-information originate`) · NAT/PAT · DHCP · Static default route · Link failover testing

## Topology

![Topology](topology.png)

```
                  [ISP + 8.8.8.8]
                        |  203.0.113.0/30
        HQ LAN ---- [R1 HQ] ------------------
   192.168.10.0/24   /      \
              10.0.12.0/30  10.0.13.0/30
                   /          \
        [R2 Branch A]-------[R3 Branch B]
              |    10.0.23.0/30    |
        192.168.20.0/24      192.168.30.0/24
```

Full addressing plan: [docs/addressing-plan.md](docs/addressing-plan.md)

## Tools

- Cisco Packet Tracer (record your version here, e.g. 8.2.x)
- Open `ospf-lab.pkt` in Packet Tracer. Screenshots in `screenshots/` need no software.

## What I configured

- Single-area OSPF (Area 0) on all three routers with manual router IDs (1.1.1.1 / 2.2.2.2 / 3.3.3.3)
- `auto-cost reference-bandwidth 1000` so link costs make sense on Gigabit links
- LAN interfaces set to passive so no OSPF hellos leak to end users
- MD5 authentication on every router-to-router link
- R1 originates a default route into OSPF toward the simulated ISP
- NAT/PAT on R1 so private addresses reach the "internet" (8.8.8.8)
- DHCP pools on each router for local LANs

Device configs: [configs/](configs/) (keys replaced with `<OSPF_KEY>`)

## Test plan and results

Details in [docs/test-plan.md](docs/test-plan.md). Fill the last column after running each test.

| # | Test | Command | Expected | Result |
|---|---|---|---|---|
| 1 | OSPF neighbors up | `show ip ospf neighbor` on R1 | R2 and R3 in FULL | |
| 2 | Routes learned | `show ip route ospf` on R2 | O routes for HQ and Branch B LANs, O*E2 default | |
| 3 | Authentication enabled | `show ip ospf interface Gi0/1` | Message digest authentication | |
| 4 | Passive LAN interfaces | `show ip protocols` | LAN interfaces listed as passive | |
| 5 | Branch A to HQ server | ping 192.168.10.10 from Branch A PC | Success | |
| 6 | Branch A to Branch B | ping Branch B PC | Success | |
| 7 | Internet | ping 8.8.8.8 | Success | |
| 8 | NAT | `show ip nat translations` on R1 | Private IPs mapped to 203.0.113.2 | |

### Failover test

1. From a Branch B PC: `tracert 192.168.10.10` (expect path directly to R1)
2. Shut the R1-R3 link: `shutdown` on R3 Gi0/1
3. `tracert` again (expect R3, R2, R1)
4. `no shutdown` and confirm the original path returns

Screenshots: `screenshots/04-failover-before.png`, `screenshots/05-failover-after.png`

## Troubleshooting log

Add two or three real problems you hit. Template:

| Problem | How I found it | Fix |
|---|---|---|
| e.g. OSPF neighbor stuck in INIT | `show ip ospf neighbor`, `debug ip ospf adj` | Key mismatch on one side |
| | | |

## Possible extensions

- Change `ip ospf cost` on a link to make it the backup path
- Wrong-key authentication test
- DR/BDR election on a shared switch segment
- Rebuild in GNS3 with real IOS images and add MPLS/VPN

## Repo layout

```
ospf-single-area-lab/
├── README.md
├── ospf-lab.pkt          (add after saving from Packet Tracer)
├── topology.png          (add a screenshot of the topology)
├── docs/
│   ├── addressing-plan.md
│   └── test-plan.md
├── configs/              (R1, R2, R3, ISP)
└── screenshots/
```
