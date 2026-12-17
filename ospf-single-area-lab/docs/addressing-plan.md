# Addressing plan

| Link | Network | Device: IP |
|---|---|---|
| HQ LAN | 192.168.10.0/24 | R1 Gi0/0: .1, Server: .10 |
| Branch A LAN | 192.168.20.0/24 | R2 Gi0/0: .1 |
| Branch B LAN | 192.168.30.0/24 | R3 Gi0/0: .1 |
| R1 to R2 | 10.0.12.0/30 | R1 Gi0/1: .1, R2 Gi0/1: .2 |
| R1 to R3 | 10.0.13.0/30 | R1 Gi0/2: .1, R3 Gi0/1: .2 |
| R2 to R3 | 10.0.23.0/30 | R2 Gi0/2: .1, R3 Gi0/2: .2 |
| R1 to ISP | 203.0.113.0/30 | R1 Se0/0/0: .2, ISP Se0/0/0: .1 |
| Simulated internet | 8.8.8.8/32 | ISP Loopback0 |

## Router IDs

| Router | Router ID |
|---|---|
| R1 (HQ) | 1.1.1.1 |
| R2 (Branch A) | 2.2.2.2 |
| R3 (Branch B) | 3.3.3.3 |

## DHCP

| Site | Pool | Excluded | Gateway | DNS |
|---|---|---|---|---|
| HQ | 192.168.10.0/24 | .1 to .10 | 192.168.10.1 | 8.8.8.8 |
| Branch A | 192.168.20.0/24 | .1 to .10 | 192.168.20.1 | 8.8.8.8 |
| Branch B | 192.168.30.0/24 | .1 to .10 | 192.168.30.1 | 8.8.8.8 |

## Packet Tracer hardware notes

- Routers: Cisco 2911 (3 Gigabit ports). R1 and the ISP router need an HWIC-2T module added (power off first) for the serial link.
- The `clock rate` command goes on the DCE end of the serial cable (configured on the ISP side here; swap if your cable is reversed).
- Switches: Cisco 2960, one per LAN.
