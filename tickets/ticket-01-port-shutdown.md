# Ticket 1 – PC-B has no network

| Field | Detail |
|---|---|
| Reported by | Sales user, PC-B |
| User's words | "PC-B has had no network since this morning. The cable was tested and is fine." |
| OSI layer | 1 (administrative) |
| Devices | SW2 |

## Scope
- **Affected:** PC-B only (Sales, SW2 Fa0/1)
- **Not affected:** PC-A (Sales, SW1) – so the router and VLAN 10 gateway are fine
- **Hypothesis:** the problem is local to PC-B's switch port on SW2

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-B | `ping 192.168.10.1` | Request timed out ×4 – problem confirmed |
| 2 | PC-A | `ping 192.168.10.1` | Replies – gateway works; fault is near PC-B |
| 3 | SW2 | `show interfaces status` | Fa0/1 status **disabled** |

```
Port      Name               Status       Vlan
Fa0/1     PC-B               disabled     10
```

"disabled" (shown as *administratively down* in `show ip interface brief`) means the port was turned off with the `shutdown` command.

## Root cause
SW2 Fa0/1 was administratively shut down, so PC-B had no link to the network.

## Fix
```
SW2(config)# interface fa0/1
SW2(config-if)# no shutdown
```

## Verification
- `show interfaces status` → Fa0/1 **connected**
- PC-B pings its gateway and PC-D in VLAN 20
- All seven verification tests pass

## Prevention
Record every `shutdown` in the change log with a reason. Use port descriptions so it is clear which ports are in use.

## Key takeaway
"The cable is fine" + "port disabled" = check for `shutdown` before anything else. No amount of cable swapping fixes an administratively down port.

Evidence: <!-- add screenshots/ticket-01-*.png -->
