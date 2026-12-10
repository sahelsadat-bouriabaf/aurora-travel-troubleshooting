# Ticket 2 – PC-C offline after a desk move

| Field | Detail |
|---|---|
| Reported by | Accounting user, PC-C |
| User's words | "PC-C was moved to a new desk yesterday. Now it can't reach anything, not even its gateway." |
| OSI layer | 2 (VLAN) |
| Devices | SW2 |

## Scope
- **Affected:** PC-C only (Accounting, SW2 Fa0/2)
- **Not affected:** PC-D (Accounting, SW1) – VLAN 20 and its gateway work
- **Clue:** a desk move means a different switch port, which may be configured for someone else
- **Hypothesis:** PC-C's new port is up but in the wrong VLAN

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-C | `ping 192.168.20.1` | Timed out – confirmed |
| 2 | PC-D | `ping 192.168.20.1` | Replies – VLAN 20 gateway works |
| 3 | SW2 | `show interfaces status` | Fa0/2 **connected** – port is up, not a shutdown |
| 4 | SW2 | `show vlan brief` | Fa0/2 listed under **VLAN 10 SALES** |

```
VLAN Name          Status    Ports
10   SALES         active    Fa0/1, Fa0/2
20   ACCOUNTING    active
```

## Root cause
SW2 Fa0/2 was an access port in VLAN 10. PC-C has a VLAN 20 address (192.168.20.13) and looks for its gateway 192.168.20.1, which only exists in VLAN 20. Placed in the Sales broadcast domain, PC-C could not reach its gateway or anything else.

## Fix
```
SW2(config)# interface fa0/2
SW2(config-if)# switchport access vlan 20
```

## Verification
- `show vlan brief` → Fa0/2 under VLAN 20 ACCOUNTING
- PC-C pings 192.168.20.1 and PC-A
- All seven verification tests pass

## Prevention
Add a "check the port's VLAN" step to the desk-move procedure. Use port descriptions that name the user and department.

## Key takeaway
A port can be **up and still wrong**. If a PC can't reach its own gateway but the port is connected, check the VLAN.

Evidence: <!-- add screenshots/ticket-02-*.png -->
