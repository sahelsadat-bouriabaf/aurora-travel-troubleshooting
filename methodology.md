# Troubleshooting method

## The six steps

| Step | Question | Example |
|---|---|---|
| 1. Read | Who is affected? Who is **not**? What changed recently? | "Accounting on SW2 is down, Accounting on SW1 works" → look between the switches |
| 2. Confirm | Can I reproduce it? | `ping` the gateway from the affected PC |
| 3. Compare | Does the same test work from a healthy device? | Same ping from a PC in the same VLAN on the other switch |
| 4. Investigate | What does the evidence say? | Show commands only – change nothing yet |
| 5. Fix | What is the smallest change that fixes the root cause? | One command on one device |
| 6. Verify | Does everything work now, and did I break anything else? | Rerun all tests, then document |

**Rule:** never change configuration before the evidence points to a cause. Random changes create new problems and hide the original one.

## Reading the symptom

| Symptom | Most likely area |
|---|---|
| One PC can't reach anything, port shows *disabled* | Port shut down (Layer 1 / admin) |
| One PC can't reach anything, port shows *err-disabled* | Port security or BPDU guard |
| One PC can't reach its own gateway, port is up | Wrong access VLAN, or PC IP settings |
| A whole VLAN fails on one switch only | Trunk between switches (allowed VLANs, native VLAN, link down) |
| A whole VLAN fails everywhere | Gateway: router sub-interface or SVI |
| Same VLAN works, other VLANs fail | PC default gateway, or inter-VLAN routing |
| Everything works but monitoring shows a link down | Redundancy problem, e.g. EtherChannel not bundled |

## Command cheat sheet by layer

| Layer | Command | Look for |
|---|---|---|
| 1 | `show ip interface brief` | down/down, administratively down |
| 1 | `show interfaces status` | disabled, err-disabled, notconnect |
| 1 | `show interfaces <if>` | CRC errors, late collisions, duplex |
| 2 | `show vlan brief` | Port in the right VLAN? |
| 2 | `show interfaces trunk` | Trunking? Native VLAN? Allowed VLANs? |
| 2 | `show etherchannel summary` | Po(SU)/(RU), members (P) |
| 2 | `show mac address-table` | Is the device's MAC learned on the expected port? |
| 2 | `show cdp neighbors` | What is really connected where |
| 2 | `show port-security interface <if>` | Secure-shutdown, violation count |
| 3 | `show running-config` (router) | Sub-interface encapsulation and IP |
| 3 | `show vlans` (router) | Which VLAN each sub-interface serves |
| 3 | `show ip route` | Connected routes for each VLAN |
| Host | `ipconfig` | IP, mask, gateway |
| Host | `ping`, `tracert` | Reachability and path |

## Incident report template

| Field | Content |
|---|---|
| Ticket | The user's words |
| Scope | Who is and isn't affected |
| Hypothesis | What I suspected and why |
| Investigation | Commands run and what each showed |
| Root cause | The exact misconfiguration and why it caused the symptom |
| Fix | Commands applied |
| Verification | Tests that prove it works |
| Prevention | How to stop it happening again |
