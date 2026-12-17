# Test plan

Record the actual output or a screenshot for each test. Save screenshots in `../screenshots/` using the names below.

| # | Test | Where | Command | Expected | Screenshot |
|---|---|---|---|---|---|
| 1 | OSPF neighbors | R1 | `show ip ospf neighbor` | R2, R3 FULL | 01-ospf-neighbors.png |
| 2 | Routing table | R2 | `show ip route` | O routes + O*E2 default | 02-routing-tables.png |
| 3 | Authentication | R1 | `show ip ospf interface Gi0/1` | Message digest auth on | 02-routing-tables.png |
| 4 | Passive interfaces | R1 | `show ip protocols` | LAN passive | 02-routing-tables.png |
| 5 | Connectivity | PCs | ping / tracert | All sites reach each other | |
| 6 | Internet | PC | ping 8.8.8.8 | Success | |
| 7 | NAT | R1 | `show ip nat translations` | Entries to 203.0.113.2 | 03-nat-translations.png |
| 8 | Failover before | Branch B PC | `tracert 192.168.10.10` | Direct to R1 | 04-failover-before.png |
| 9 | Failover after | Branch B PC | shut R3 Gi0/1, then `tracert` | Via R2 to R1 | 05-failover-after.png |
| 10 | Recovery | R3 | `no shutdown` | Direct path returns | |

## Optional negative tests (good for the troubleshooting log)

- Wrong OSPF key on one side: neighbor should drop
- Mismatched hello/dead timers: neighbor will not form
- Remove `passive-interface` on a LAN: observe hellos on the LAN
