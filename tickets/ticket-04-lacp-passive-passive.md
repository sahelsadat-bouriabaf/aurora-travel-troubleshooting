# Ticket 4 – Port-channel1 down

| Field | Detail |
|---|---|
| Reported by | Network monitoring |
| Alert | "Port-channel1 between SW1 and SW2 is DOWN. No user complaints." |
| OSI layer | 2 (EtherChannel) |
| Devices | SW1, SW2 |

## Scope
- **Users:** not affected – traffic still flows over a single stand-alone link
- **Impact:** redundancy and extra bandwidth lost; a single cable failure would now cause an outage
- **Hypothesis:** the LACP bundle did not form – check the negotiation settings on both sides

## Investigation

| # | Where | Command | Result |
|---|---|---|---|
| 1 | SW1 | `show etherchannel summary` | Po1 **(SD)**, members **(I)** stand-alone |
| 2 | SW2 | `show etherchannel summary` | Same |
| 3 | SW1, SW2 | `show running-config` | `channel-group 1 mode passive` on **both** switches |

```
Group  Port-channel  Protocol    Ports
1      Po1(SD)       LACP        Fa0/23(I) Fa0/24(I)
```
Flags: S = Layer 2, D = down, I = stand-alone.

## Root cause
Both switches were set to LACP **passive**. Passive ports only answer LACP negotiation; they never start it. With no active side, the bundle never formed and the ports ran as separate links, with Spanning Tree blocking one of them.

## Fix
```
SW1(config)# interface range fa0/23 - 24
SW1(config-if-range)# channel-group 1 mode active
```

## Verification
- `show etherchannel summary` → **Po1(SU)**, Fa0/23**(P)** Fa0/24**(P)**
- All seven verification tests pass

## Prevention
Standardise on LACP **active** on both ends of every EtherChannel. Monitor port-channel state, not just user reachability.

## Key takeaway
Not every incident has an unhappy user. A network that "works" can still have lost its redundancy. Passive + passive = no channel.

Evidence: <!-- add screenshots/ticket-04-*.png -->
