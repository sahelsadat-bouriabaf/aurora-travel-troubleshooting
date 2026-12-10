# Ticket 5 – Accounting can't reach its gateway

| Field | Detail |
|---|---|
| Reported by | Accounting team |
| User's words | "Accounting PCs can't reach their gateway or Sales. Sales is fine. Someone changed the router last night." |
| OSI layer | 2/3 (router-on-a-stick) |
| Devices | R1 |

## Scope
- **Affected:** all of VLAN 20, on both switches
- **Not affected:** VLAN 10
- **Clue:** a router change last night
- **Hypothesis:** a whole VLAN failing everywhere points to its gateway – R1's VLAN 20 sub-interface

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-C, PC-D | `ping 192.168.20.1` | Both time out – whole VLAN affected |
| 2 | R1 | `show ip interface brief` | G0/0.20 192.168.20.1 **up/up** – looks healthy |
| 3 | R1 | `show running-config` | G0/0.20 has `encapsulation dot1Q 30` |
| 4 | R1 | `show vlans` | Sub-interface G0/0.20 serves **VLAN 30** |

```
interface GigabitEthernet0/0.20
 encapsulation dot1Q 30
 ip address 192.168.20.1 255.255.255.0
```

## Root cause
R1 G0/0.20 was tagged for VLAN 30 instead of VLAN 20. Frames from Accounting arrive tagged VLAN 20; no sub-interface accepted them, so the VLAN 20 gateway was unreachable even though the interface showed up/up.

## Fix
```
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
```

## Verification
- `show vlans` on R1 → G0/0.20 serves VLAN 20
- PC-C and PC-D ping 192.168.20.1 and the Sales PCs
- All seven verification tests pass

## Prevention
Peer-review router changes before applying them, and run the connectivity tests straight after every change window.

## Key takeaway
"up/up" does not mean "correct". The sub-interface number (.20) is only a name; the **encapsulation dot1Q** value decides which VLAN it serves.

Evidence: <!-- add screenshots/ticket-05-*.png -->
