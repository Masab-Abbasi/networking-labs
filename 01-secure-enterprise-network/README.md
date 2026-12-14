# Secure Enterprise Network (Cisco Packet Tracer)

Two-site network (head office + branch) with single-area OSPFv2, an extended ACL, PAT, SSH-only management and TFTP configuration backup.
Course: Computer Networks (CSC275), COMSATS University Islamabad.

![Topology](images/topology.png)

## Addressing
| Device | Interface | IP | Mask |
|---|---|---|---|
| R1 | G0/0/0 | 10.67.254.2 | 255.255.255.252 |
| R1 | G0/0/1 | 192.168.1.1 | 255.255.255.0 |
| R1 | Lo0 | 10.52.0.1 | 255.255.255.248 |
| R2 | G0/0/0 | 10.67.254.1 | 255.255.255.252 |
| R2 | G0/0/1 | 10.67.1.1 | 255.255.255.0 |
| R2 | Lo0 | 209.165.201.1 | 255.255.255.224 |
| PC-A | NIC | 192.168.1.50 | 255.255.255.0 |
| PC-B | NIC | 10.67.1.50 | 255.255.255.0 |

## What is configured
- OSPFv2 area 0: manual router IDs, passive interfaces, 1 Gbps reference bandwidth, R2 as DR, default route originated by R2
- Extended ACL R2-SECURITY on R2 G0/0/0 (inbound): web only from 10.0.0.0/8, SSH to the server blocked from the branch
- PAT on R1 for 192.168.1.0/24
- SSH-only VTY access, local accounts, enable secret, login banner, unused switch ports shut down
- TFTP backup of all four devices to PC-B, with a restore procedure

## Verification
| Test | Before ACL | After ACL |
|---|---|---|
| PC-A to PC-B ping | Success | Success |
| PC-A to https://209.165.201.1 | Success | Blocked |
| PC-A SSH to 209.165.201.1 | Success | Blocked |
| PC-B SSH to 209.165.201.1 | Success | Success |

## Known limitations
- Hello is 30 s but Packet Tracer keeps the dead interval at 40 s, so one lost hello can drop the neighbour; it should be set explicitly.
- VTY lines accept only SSH but are not restricted by source address (no access-class).
- Lab passwords are short and TFTP is unencrypted; production use needs AAA, OSPF authentication and SCP/SFTP.
- The ACL ends with permit ip any any; per-department ACLs would tighten control.

## Files
- secure-enterprise-network.pkt: open in Cisco Packet Tracer
- configs/: final configuration of R1, R2, S1 and S2 (passwords redacted)
