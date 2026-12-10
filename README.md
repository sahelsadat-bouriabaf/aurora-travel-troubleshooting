# Aurora Travel – Cisco Network Troubleshooting Case Studies

Seven realistic network incidents in a small company network, each diagnosed and fixed with Cisco IOS show commands and a structured troubleshooting method, then written up as a professional incident report.

> Lab project built while studying for the Cisco CCNA (200-301). Aurora Travel is a fictional company. All faults were introduced on purpose in a lab so they could be found and fixed.

---

## Why this project

Building a network shows you can follow a design. **Fixing a broken one** shows you understand how it works. Each case study here follows the same method a helpdesk or NOC engineer uses: scope the problem, form a hypothesis, prove it with evidence, make one targeted fix, and verify.

---

## The network

```mermaid
graph TD
  R1[R1 router<br/>router-on-a-stick<br/>G0/0.10 = 192.168.10.1<br/>G0/0.20 = 192.168.20.1]
  SW1[SW1 2960]
  SW2[SW2 2960]
  R1 ---|802.1Q trunk G0/0 - G0/1| SW1
  SW1 ===|Port-channel1 LACP<br/>Fa0/23-24, trunk VLAN 10,20| SW2
  SW1 ---|Fa0/1 VLAN 10| A[PC-A Sales<br/>192.168.10.11]
  SW1 ---|Fa0/2 VLAN 20| D[PC-D Accounting<br/>192.168.20.14]
  SW2 ---|Fa0/1 VLAN 10| B[PC-B Sales<br/>192.168.10.12]
  SW2 ---|Fa0/2 VLAN 20| C[PC-C Accounting<br/>192.168.20.13]
```

| VLAN | Name | Subnet | Gateway (R1 sub-interface) |
|---|---|---|---|
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 (G0/0.10) |
| 20 | ACCOUNTING | 192.168.20.0/24 | 192.168.20.1 (G0/0.20) |

Technologies: VLANs, 802.1Q trunks, router-on-a-stick inter-VLAN routing, LACP EtherChannel, port security.
Working configurations: [`network/`](network/)

---

## Troubleshooting method

Every ticket follows the same six steps ([full method and command cheat sheet](methodology.md)):

1. **Read** – who is affected, who is not, and what changed?
2. **Confirm** – reproduce the problem from the affected device
3. **Compare** – test from a working device to narrow down where the fault is
4. **Investigate** – show commands only; no changes yet
5. **Fix** – one small, targeted change
6. **Verify** – rerun the connectivity tests and document the result

---

## Case studies

| # | Ticket | OSI layer | Root cause | Key command |
|---|---|---|---|---|
| 1 | [PC-B has no network](tickets/ticket-01-port-shutdown.md) | 1 | Switch port administratively shut down | `show interfaces status` |
| 2 | [PC-C offline after a desk move](tickets/ticket-02-wrong-access-vlan.md) | 2 | Access port in the wrong VLAN | `show vlan brief` |
| 3 | [Accounting on SW2 offline](tickets/ticket-03-trunk-allowed-vlan.md) | 2 | VLAN 20 missing from the trunk allowed list | `show interfaces trunk` |
| 4 | [Port-channel1 down](tickets/ticket-04-lacp-passive-passive.md) | 2 | LACP passive on both sides | `show etherchannel summary` |
| 5 | [Accounting can't reach its gateway](tickets/ticket-05-subinterface-encapsulation.md) | 2/3 | Router sub-interface tagged for the wrong VLAN | `show vlans` (router) |
| 6 | [PC-D can't leave its VLAN](tickets/ticket-06-wrong-default-gateway.md) | 3 | Wrong default gateway on the PC | `ipconfig` |
| 7 | [PC-A offline after a visitor](tickets/ticket-07-port-security-err-disabled.md) | Security | Port-security violation, port err-disabled | `show port-security interface` |

### Verification tests (run after every fix)

| Test | Proves |
|---|---|
| Each PC pings its own gateway | Access port, VLAN and trunk path to the router work |
| PC-A → PC-C and PC-B → PC-D | Inter-VLAN routing works across both switches |
| `show etherchannel summary` shows Po1(SU), members (P) | The LACP bundle is up |

---

## Repository contents

| Folder | Contents |
|---|---|
| [`network/`](network/) | Working (baseline) configuration of every device + cabling |
| [`fault-injection/`](fault-injection/) | The exact commands used to create each fault, so anyone can reproduce the lab |
| [`tickets/`](tickets/) | Seven incident reports |
| [`methodology.md`](methodology.md) | Troubleshooting method and command cheat sheet by OSI layer |
| [`screenshots/`](screenshots/) | Evidence from Packet Tracer |
| [`packet-tracer/`](packet-tracer/) | The baseline `.pkt` file |

---

## What I learned

<!-- Write 3–5 sentences in your own words. For example: which ticket was hardest, which command you now reach for first, and how comparing a working device with a broken one saved time. -->

## Tools

Cisco Packet Tracer · Cisco IOS (2911 router, 2960 switches)

## Related project

[Northbridge Logistics – HQ Office Network](https://github.com/sahelsadat-bouriabaf/northbridge-hq-network) – designing and building a secure multi-VLAN network.
