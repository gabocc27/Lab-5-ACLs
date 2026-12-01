# Lab 5: Access Control Lists (ACLs) in Packet Tracer

🇪🇸 [Leer en español](README.es.md)

## Objective
Use standard and extended ACLs on a Cisco router to control which traffic can reach a web server, and verify the result with `show access-lists` and Packet Tracer Simulation mode.

## Topology
| Device | Interface | IP address |
|---|---|---|
| R1 (2911) | Gi0/0 (LAN 10) | 192.168.10.1/24 |
| R1 (2911) | Gi0/1 (LAN 20) | 192.168.20.1/24 |
| PC1 | NIC | 192.168.10.10 (gw 192.168.10.1) |
| PC2 | NIC | 192.168.10.11 (gw 192.168.10.1) |
| PC3 | NIC | 192.168.20.10 (gw 192.168.20.1) |
| Web server | NIC (HTTP on) | 192.168.20.100 (gw 192.168.20.1) |

LAN 10 connects through SW1 and LAN 20 through SW2.

## Goals
1. Block PC2 from reaching LAN 20 (standard ACL).
2. Let LAN 10 reach the web server over HTTP, but block ICMP (ping) to it (extended ACL).

## Configuration on R1

### Standard ACL (source IP only), applied close to the destination
```
access-list 10 deny host 192.168.10.11
access-list 10 permit 192.168.10.0 0.0.0.255
interface gigabitEthernet0/1
 ip access-group 10 out
```

### Extended ACL (protocol, source, destination, port), applied close to the source
```
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
access-list 100 deny icmp 192.168.10.0 0.0.0.255 host 192.168.20.100
access-list 100 permit ip any any
interface gigabitEthernet0/0
 ip access-group 100 in
```

## Results
| Test | Before ACLs | After ACLs |
|---|---|---|
| PC2 → server (ping and web) | Works | Blocked by ACL 10 |
| PC1 → server (web page) | Works | Works (permit tcp eq 80) |
| PC1 → server (ping) | Works | Blocked by ACL 100 (ICMP) |
| PC1 → router (ping) | Works | Works (permit ip any any) |

### Evidence
| Screenshot | What it shows |
|---|---|
| `screenshots/show-access-lists.png` | Match counters for both ACLs |
| `screenshots/pc2-blocked-standard.png` | PC2 blocked by the standard ACL |
| `screenshots/pc1-ping-ok.png` | PC1 still has access |
| `screenshots/web-page-open.png` | Web page opens from PC1 |
| `screenshots/acl-layer3-denied.png` | Simulation: ping denied by `deny icmp` on Gi0/0 |
| `screenshots/acl-http-permitted.png` | Simulation: HTTP permitted by `permit tcp ... eq www` |

## What I learned
- ACLs are evaluated **top-down**; the first match wins, and there is an **implicit deny** at the end. That is why `permit ip any any` goes last.
- **Standard** ACLs filter by source IP only, so they go near the destination. **Extended** ACLs filter by protocol, addresses and port, so they go near the source.
- Wildcard masks are the inverse of subnet masks (`0.0.0.255` matches a /24).
- `show access-lists` counters prove which rule matched.
- In Simulation mode, the router generates an ICMP "Administratively Prohibited" message when it denies a ping, and the dropped packet shows empty Out Layers.
- IP addresses stay the same end to end, while MAC addresses are rewritten at each hop.

## Files
- `lab5-acls.pkt`: Packet Tracer file with both ACLs applied.
