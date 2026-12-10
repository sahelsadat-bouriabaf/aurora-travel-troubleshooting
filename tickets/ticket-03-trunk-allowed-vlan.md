# Ticket 3 – Accounting on SW2 offline

| Field | Detail |
|---|---|
| Reported by | Accounting team |
| User's words | "All of Accounting on SW2 (PC-C) is offline. Accounting on SW1 (PC-D) works fine." |
| OSI layer | 2 (trunk) |
| Devices | SW1, SW2 |

## Scope
- **Affected:** VLAN 20 users on SW2
- **Not affected:** VLAN 20 users on SW1; VLAN 10 users on both switches
- **Hypothesis:** VLAN 20 is not crossing the link between SW1 and SW2 – the router is reached through SW1, so SW2's VLAN 20 traffic must cross Port-channel1

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-C | `ping 192.168.20.1` | Timed out – confirmed |
| 2 | PC-B | `ping 192.168.10.1` | Replies – the SW1–SW2 link itself works for VLAN 10 |
| 3 | SW2 | `show interfaces trunk` | Po1 allows **10,20** |
| 4 | SW1 | `show interfaces trunk` | Po1 allows **10** only |

```
SW1# show interfaces trunk
Port        Vlans allowed on trunk
Po1         10
Gig0/1      1-1005
```

## Root cause
VLAN 20 had been removed from the allowed VLAN list on SW1 Port-channel1. Frames from VLAN 20 on SW2 were dropped at SW1, so SW2's Accounting users could not reach the gateway behind SW1.

## Fix
```
SW1(config)# interface port-channel 1
SW1(config-if)# switchport trunk allowed vlan add 20
```
`add` keeps the existing list and appends VLAN 20; retyping the whole list risks removing another VLAN by mistake.

## Verification
- `show interfaces trunk` on SW1 → Po1 allows 10,20
- PC-C pings its gateway and PC-A
- All seven verification tests pass

## Prevention
Always use `switchport trunk allowed vlan add` / `remove`, never a full retype. Compare both ends of a trunk after every change.

## Key takeaway
When **one VLAN fails on one switch only**, look at the trunk between switches – and check **both ends**.

Evidence: <!-- add screenshots/ticket-03-*.png -->
