# Ticket 7 – PC-A offline after a visitor

| Field | Detail |
|---|---|
| Reported by | Sales user, PC-A |
| User's words | "PC-A lost its connection after a visitor plugged a device into its desk port. The visitor has left." |
| OSI layer | Security / Layer 2 |
| Devices | SW1 |

## Scope
- **Affected:** PC-A only (SW1 Fa0/1)
- **Clue:** an unknown device was connected to a port protected by port security
- **Hypothesis:** port security detected an unauthorised MAC address and shut the port

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-A | `ping 192.168.10.1` | Timed out – confirmed |
| 2 | SW1 | `show interfaces status` | Fa0/1 **err-disabled** |
| 3 | SW1 | `show port-security interface fa0/1` | Port status **Secure-shutdown**, violation count **1**, last source MAC not PC-A's |

```
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Last Source Address:Vlan   : 00E0.F7AA.1234:10
Security Violation Count   : 1
```

## Root cause
Fa0/1 allows one sticky MAC address (PC-A). The visitor's device sent frames from a different MAC, which triggered a violation in **shutdown** mode, putting the port into err-disabled state. The security feature worked as designed.

## Fix
First confirm the unauthorised device has been removed and PC-A is reconnected, then reset the port:
```
SW1(config)# interface fa0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

## Verification
- `show interfaces status` → Fa0/1 **connected**
- `show port-security interface fa0/1` → Secure-up
- PC-A pings its gateway and PC-C; all seven verification tests pass

## Prevention
Keep port security on user ports. Optionally configure `errdisable recovery cause psecure-violation` with an interval so ports recover automatically, and tell staff not to let visitors use desk ports – offer the guest Wi-Fi instead.

## Key takeaway
An err-disabled port is often a **security control doing its job**. Find out what triggered it before you re-enable the port.

Evidence: <!-- add screenshots/ticket-07-*.png -->
