# Lab 5: Access Control Lists (ACLs) in Packet Tracer

🇪🇸 [Leer en español](README.es.md)

## Objective
Use standard and extended ACLs on a Cisco router to control which traffic can reach a web server, and verify the result with `show access-lists` and Packet Tracer Simulation mode.

## Topology
<img src="topology.png" alt="Lab 5 topology" width="800">

| Device | Interface | IP address |
|---|---|---|
| R1 (2911) | Gi0/0 (LAN 10) | 192.168.10.1/24 |
| R1 (2911) | Gi0/1 (LAN 20) | 192.168.20.1/24 |
| PC1 | NIC | 192.168.10.10 (gw 192.168.10.1) |
| PC2 | NIC | 192.168.10.11 (gw 192.168.10.1) |
| PC3 | NIC | 192.168.20.10 (gw 192.168.20.1) |
| PC4 | NIC | 192.168.20.11 (gw 192.168.20.1) |
| Web server (HTTP on) | NIC | 192.168.20.100 (gw 192.168.20.1) |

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

### 1. Before any ACL: traffic reaches the server
<img src="ping-before-acl.png" alt="Ping to the server before ACLs" width="600">

### 2. Standard ACL: PC2 is blocked, PC1 still works
PC2 gets `Destination host unreachable` from R1 (192.168.10.1), not from the server:

<img src="pc2-blocked-standard.png" alt="PC2 blocked by the standard ACL" width="600">

PC1 still reaches the server:

<img src="pc1-ping-ok.png" alt="PC1 ping works" width="600">

### 3. Extended ACL: web works, ping is blocked
The web page opens from PC1:

<img src="web-page-open.png" alt="Web page opens from PC1" width="700">

The ping to the server fails:

<img src="pc1-ping-blocked-extended.png" alt="PC1 ping to the server is blocked" width="600">

### 4. Verification with `show access-lists`
The match counters show which rules were applied:

<img src="show-access-lists.png" alt="show access-lists output" width="600">

### 5. Packet Tracer Simulation: what R1 does with each packet
The ping matches `deny icmp` and is dropped:

<img src="acl-layer3-denied.png" alt="Ping denied by ACL 100 in Simulation" width="600">

The web request matches `permit tcp ... eq www` and is forwarded:

<img src="acl-http-permitted.png" alt="HTTP permitted by ACL 100 in Simulation" width="600">

## What I learned
- ACLs are evaluated **top-down**; the first match wins, and there is an **implicit deny** at the end. That is why `permit ip any any` goes last.
- **Standard** ACLs filter by source IP only, so they go near the destination. **Extended** ACLs filter by protocol, addresses and port, so they go near the source.
- Wildcard masks are the inverse of subnet masks (`0.0.0.255` matches a /24).
- `show access-lists` counters prove which rule matched.
- A blocked ping returns `Destination host unreachable` from the router, not from the server. Looking at who sends the reply helps locate the device that is stopping the traffic.
- In Simulation mode, a dropped packet shows empty *Out Layers*, and the router generates an ICMP "Administratively Prohibited" message.
- IP addresses stay the same end to end, while MAC addresses are rewritten at each hop.

## Files
- [`Lab 5.pkt`](Lab%205.pkt): Packet Tracer file for this lab.
