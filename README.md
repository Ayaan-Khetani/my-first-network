# My First Network – Small Office Behind a Cisco ASA 5505

A small-office network I designed and built in **Cisco Packet Tracer** as a Computer Networking Technician student at Saskatchewan Polytechnic.

![Topology](topology.png)

## What's in it

| Zone | Devices |
|---|---|
| Internet | ISP router (Cisco 2911), INTERNET-SRV (8.8.8.8, www.example.com) |
| Edge | Cisco ASA 5505 firewall, R1 (Cisco 2911) |
| Office LAN | SW1 and SW2 (Cisco 2960), SRV-WEB, STAFF-PC1/2/3 |
| Guest Wi-Fi | GUEST-AP access point, GUEST-LAPTOP |

## Addressing

| Network | Subnet | Notes |
|---|---|---|
| ISP ↔ ASA | 203.0.113.0/30 | ASA outside 203.0.113.2 |
| ASA ↔ R1 | 10.0.0.0/30 | ASA inside 10.0.0.1 |
| VLAN 10 STAFF | 192.168.10.0/24 | DHCP |
| VLAN 20 SERVERS | 192.168.20.0/24 | www.mylab.local |
| VLAN 30 GUEST-WIFI | 192.168.30.0/24 | DHCP, ACL GUEST-IN |
| VLAN 99 MGMT | 192.168.99.0/24 | SW1 .2, SW2 .3 |
| VLAN 999 BLACKHOLE | none | Unused ports, shut down |

## Features configured

- **Firewall/NAT:** Dynamic PAT on the ASA for 192.168.0.0/16, with inspection for ICMP, DNS and HTTP
- **Routing:** Inter-VLAN routing on R1, default route to the ASA (10.0.0.1)
- **VLANs:** Separate staff, server, guest and management networks
- **Guest isolation:** ACL GUEST-IN keeps guest Wi-Fi off the internal networks
- **Redundancy:** Dual trunk links between switches. Rapid STP with SW1 as root bridge, so SW2 Fa0/24 blocks as a backup trunk
- **Layer 2 security:** DHCP snooping on VLANs 10 and 30, sticky port security, unused ports in a shutdown blackhole VLAN
- **Secure management:** SSH v2 only, dedicated management VLAN
- **Services:** DHCP and an internal web server (www.mylab.local)

## How to open

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a NetAcad account).
2. Download `my-first-network.pkt` from this repo.
3. Open it in Packet Tracer.

## Author

**Ayaan Khetani** · Computer Networking Technician student, Saskatchewan Polytechnic
[LinkedIn](https://www.linkedin.com/in/ayaankhetani)
