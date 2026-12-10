# Ticket 6 – PC-D can't leave its VLAN

| Field | Detail |
|---|---|
| Reported by | Accounting user, PC-D |
| User's words | "PC-D can talk to PC-C, but can't reach Sales or anything outside Accounting." |
| OSI layer | 3 (host configuration) |
| Devices | PC-D |

## Scope
- **Works:** PC-D ↔ PC-C (same VLAN, same subnet)
- **Fails:** PC-D → any other subnet
- **Hypothesis:** local traffic doesn't need a gateway, remote traffic does – check PC-D's default gateway

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | PC-D | `ping 192.168.20.13` (PC-C) | Replies – same-VLAN traffic works |
| 2 | PC-D | `ping 192.168.10.11` (PC-A) | Timed out – inter-VLAN fails |
| 3 | PC-C | `ping 192.168.10.11` | Replies – routing itself works |
| 4 | PC-D | `ipconfig` | Default gateway **192.168.20.254** |

```
IPv4 Address......: 192.168.20.14
Subnet Mask.......: 255.255.255.0
Default Gateway...: 192.168.20.254
```

## Root cause
PC-D was configured with gateway 192.168.20.254, an address no device uses. Traffic for other subnets was sent to a gateway that does not exist.

## Fix
On PC-D: Desktop → IP Configuration → Default Gateway `192.168.20.1`
(or in the command prompt: `ipconfig 192.168.20.14 255.255.255.0 192.168.20.1`)

## Verification
- `ipconfig` → gateway 192.168.20.1
- PC-D pings PC-A and PC-B
- All seven verification tests pass

## Prevention
Use DHCP for user PCs so gateways are handed out centrally; keep static settings for servers and network devices only.

## Key takeaway
"Same VLAN works, other VLANs don't" on **one** PC = check that PC's default gateway before touching the network.

Evidence: <!-- add screenshots/ticket-06-*.png -->
