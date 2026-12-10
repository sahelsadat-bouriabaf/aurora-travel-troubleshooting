# Fault injection

Each fault is applied to a fresh copy of `aurora-baseline.pkt`. Apply **one** fault, save the file as `ticket-0X.pkt`, and troubleshoot from the symptom only. For a realistic exercise, ask someone else to apply the fault.

| Ticket | Device | Commands / action |
|---|---|---|
| 1 | SW2 | `configure terminal` → `interface fa0/1` → `shutdown` |
| 2 | SW2 | `configure terminal` → `interface fa0/2` → `switchport access vlan 10` |
| 3 | SW1 | `configure terminal` → `interface port-channel 1` → `switchport trunk allowed vlan 10` |
| 4 | SW1 | `configure terminal` → `interface range fa0/23 - 24` → `no channel-group 1` → `channel-group 1 mode passive` |
| 5 | R1 | `configure terminal` → `interface g0/0.20` → `encapsulation dot1Q 30` |
| 6 | PC-D | Desktop → IP Configuration → Default Gateway `192.168.20.254` |
| 7 | PC-A | Config tab → change the MAC address (e.g. `0000.1111.2222`), then ping the gateway. The new MAC breaks the sticky port-security rule and SW1 Fa0/1 goes err-disabled. To finish the scenario, set the original MAC back before fixing the port. |
