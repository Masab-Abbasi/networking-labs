# VLSM, IPv6 and SSH Hardening (Cisco Packet Tracer)

Dual-stack network behind R1, with serial links to Central and ISP, NAT overload on Central, and a web server with DNS A and AAAA records.
Course: Computer Networks, COMSATS University Islamabad.

![Topology](images/topology.png)

The web server (64.100.0.3/29, 2001:db8:cafe::3/64) connects to ISP G0/0 and is not in this screenshot.

## VLSM plan (192.168.0.0/24)
| Network | Hosts | Subnet | Usable range |
|---|---|---|---|
| Staff | 100 | 192.168.0.0/25 | .1 - .126 |
| Sales | 50 | 192.168.0.128/26 | .129 - .190 |
| IT | 25 | 192.168.0.192/27 | .193 - .222 |
| Guest (future) | 25 | 192.168.0.224/27 | .225 - .254 |

IPv6: 2001:db8:acad::/64 (Staff), 2001:db8:acad:1::/64 (Sales), 2001:db8:acad:2::/64 (IT); router links 2001:db8:2::/64 and 2001:db8:1::/64; web server 2001:db8:cafe::/64.

## What is configured
- IPv4 and IPv6 addressing with static routes for both, and ipv6 unicast-routing on the routers
- NAT overload on Central for 192.168.0.0/24
- SSH v2 on R1 with login block-for (4 failures within 120 s blocks logins for 180 s)
- Enable secret, exec-timeout, service password-encryption, login banner
- Web server with DNS: www.cui.pka (A) and www.cui6.pka (AAAA)

## Verification
- Staff, Sales and IT browse www.cui.pka; Staff browses www.cui6.pka over IPv6
- IPv6 pings across R1 show TTL 127; ISP pings the web server over IPv4 and IPv6

## Known limitations
- S2 and S3 use a plain VTY password instead of SSH. Fix: ip domain-name, crypto key generate rsa, a local user, login local, transport input ssh.

## Files
- vlsm-ipv6-ssh-nat.pkt: open in Cisco Packet Tracer, click a device, open CLI and run show running-config to see its configuration
