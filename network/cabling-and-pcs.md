# Cabling and PC settings

## Devices (Cisco Packet Tracer)

| Device | Model |
|---|---|
| R1 | 2911 router |
| SW1, SW2 | 2960-24TT switches |
| PC-A, PC-B, PC-C, PC-D | PC-PT |

## Cabling

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| R1 | G0/0 | SW1 | G0/1 | Copper Straight-Through |
| SW1 | Fa0/23 | SW2 | Fa0/23 | Copper Cross-Over |
| SW1 | Fa0/24 | SW2 | Fa0/24 | Copper Cross-Over |
| SW1 | Fa0/1 | PC-A | Fa0 | Copper Straight-Through |
| SW1 | Fa0/2 | PC-D | Fa0 | Copper Straight-Through |
| SW2 | Fa0/1 | PC-B | Fa0 | Copper Straight-Through |
| SW2 | Fa0/2 | PC-C | Fa0 | Copper Straight-Through |

## PC settings (Desktop → IP Configuration → Static)

| PC | Department | IP address | Mask | Default gateway |
|---|---|---|---|---|
| PC-A | Sales (VLAN 10) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC-B | Sales (VLAN 10) | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC-C | Accounting (VLAN 20) | 192.168.20.13 | 255.255.255.0 | 192.168.20.1 |
| PC-D | Accounting (VLAN 20) | 192.168.20.14 | 255.255.255.0 | 192.168.20.1 |

After setting up, ping from every PC once so port security learns each PC's MAC address (sticky). Then save the file as `aurora-baseline.pkt`.
