### Linux Server (linuxsrv)

## Overview
This server provides supporting network services for the lab topology:

- **DHCP**: dynamic IP addressing for user VLANs (HQ and branch sites).
- **TACACS+**: centralized AAA (authentication, authorization, accounting) for network devices.

The lab focuses on networking, so the server is kept minimal and runs only these two services.

## 2. Server Information

| Item | Value |
|---|---|
| Hostname | linuxsrv |
| Operating System | Ubuntu Linux |
| Kernel | 6.8.0-85-generic |
| IP Address | 10.10.30.100/24 |
| Interface | ens3 |
| Connected To | HQ_CORE_SW1, port Gi0/3 |
| VLAN  | VLAN 30 |
| Default Gateway | 10.10.30.1/24 |

## 3. DHCP Service
- Software: ISC DHCP Server
- Version: 4.4.3-P1
- Developer: Internet Systems Consortium (ISC)
- Source: <sudo apt install isc-dhcp-server>
- Config file: /etc/dhcp/dhcpd.conf
- Listening interface: ens3
- Port: UDP 67(server) | UDP 68(client)

| Subnet/netmask |          IP   Range         | Default router   |   DNS   |
|:--------------:|:---------------------------:|:----------------:|:-------:|
|  10.10.10.0/24 | 10.10.10.150 - 10.10.10.200 |   10.10.10.1     | 8.8.8.8 |
|  10.10.20.0/24 | 10.10.20.150 - 10.10.20.200 |   10.10.20.1     | 8.8.8.8 |
|  10.10.40.0/24 | 10.10.40.150 - 10.10.40.200 |   10.10.40.1     | 8.8.8.8 |
|  10.20.10.0/24 | 10.20.10.150 - 10.20.10.200 |   10.20.10.1     | 8.8.8.8 |
|  10.20.20.0/24 | 10.20.20.150 - 10.20.20.200 |   10.20.20.1     | 8.8.8.8 |
|  10.20.40.0/24 | 10.20.40.150 - 10.20.40.200 |   10.20.40.1     | 8.8.8.8 |
|  10.30.10.0/24 | 10.30.10.150 - 10.30.30.200 |   10.30.10.1     | 8.8.8.8 |
|  10.30.20.0/24 | 10.30.20.150 - 10.30.30.200 |   10.30.20.1     | 8.8.8.8 |
|  10.30.40.0/24 | 10.30.40.150 - 10.30.40.200 |   10.30.40.1     | 8.8.8.8 |

##4. Tacacs+ Service
- Software: `tac_plus-ng` by Marc Huber
- Source: https://github.com/MarcJHuber/event-driven-servers
- Version: commit `513d98041051b21df551704f229aabd0ff5108d4` (2025-10-11)
- Listening port: TCP 49

|   SERVER   IP   | Port |     Devices    | Device address   | Shared   key | Group  |    Profile    |  User |
|:---------------:|:----:|:--------------:|:----------------:|:------------:|--------|:-------------:|:-----:|
|                 |  49  |   HQ_EDGE_R1   |    1.1.1.1/32    |    123456    | admins | admin-profile | admin |
|                 |  49  |   HQ_CORE_SW1  |  10.10.99.11/32  |    123456    | admins | admin-profile | admin |
|                 |  49  |   HQ_CORE_SW2  |  10.10.99.12/32  |    123456    | admins | admin-profile | admin |
|                 |  49  |  HQ_ACCESS_SW1 |  10.10.99.13/32  |    123456    | admins | admin-profile | admin |
| 10.10.30.100    |  49  |  HQ_ACCESS_SW2 |  10.10.99.14/32  |    123456    | admins | admin-profile | admin |
|                 |  49  |   BR1_EDGE_R1  |    2.2.2.2/32    |    123456    | admins | admin-profile | admin |
|                 |  49  | BR1_ACCESS_SW1 |  10.20.99.11/32  |    123456    | admins | admin-profile | admin |
|                 |  49  |   BR2_EDGE_R1  |    3.3.3.3/32    |    123456    | admins | admin-profile | admin |
|                 |  49  | BR2_ACCESS_SW1 |  10.30.99.11/32  |    123456    | admins | admin-profile | admin |