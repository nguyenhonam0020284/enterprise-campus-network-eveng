### HQ_EDGE_R1

## **1. IP Configuration**

|    Interface    |    IP/Netmask    | Status |
|:---------------:|:----------------:|:------:|
|    Loopback0    |    1.1.1.1/32    |   up   |
| GigaEthernet0/0 |        N/A       |   up   |
| GigaEthernet0/1 |   172.16.2.1/24  |   up   |
| GigaEthernet0/2 |   172.16.1.1/24  |   up   |
| GigaEthernet0/3 |        N/A       |  Down  |
|     Dialer0     |   100.0.0.1/24   |   up   |
|     Tunnel0     | 192.168.100.1/24 |   up   |

## **2. PPPOE Configuration**

|    Parameter   |       Value       | Interface |
|:--------------:|:-----------------:|:---------:|
|  PPPOE Client  |       Enable      |    G0/0   |
|   Dialer pool  |         1         |  dialer0  |
|  Encapsulation |        PPP        |  dialer0  |
|  IP Addressing |     Negotiated    |  dialer0  |
|                |                   |           |
| Authentication | Usename:HQ_Router |  dialer0  |
|                |   Password: 123   |  dialer0  |

## **3. OSPF Configuration**

| Process ID | Router   ID |     Network    | Wildcard   mask | Area | Default Information Originate |
|:----------:|:-----------:|:--------------:|:---------------:|:----:|:-----------------------------:|
|      1     |   1.1.1.1   |    10.10.0.0   |   0.0.255.255   |   0  |             Enable            |
|      1     |   1.1.1.1   |   172.16.0.0   |   0.0.255.255   |   0  |             Enable            |
|      1     |   1.1.1.1   | 192.168.100.0  |    0.0.0.255    |   0  |             Enable            |

## **4. Static route configuration

| Destination   Prefix |   Mask  | Next-hop |
|:--------------------:|:-------:|:--------:|
|        0.0.0.0       | 0.0.0.0 |  Dialer0 |

## **5. ACL Configuration**
- ** ACL mode: Stadard**
- ** ACL Name: 99**
- ** Packet flow: N/A**
- ** Interface: N/A**

| Sequence   Number |   | Action | Protocol |        Source        | S-Port | Destination | D-Port/ICMP |
|:-----------------:|:-:|:------:|:--------:|:--------------------:|:------:|:-----------:|:-----------:|
|         10        |   |  deny  |    IP    | 10.10.99.0 0.0.0.255 |   N/A  |     any     |     N/A     |
|         20        |   | permit |    IP    |         any          |   N/A  |     any     |     N/A     |

- ** ACL mode: Stadard**
- ** ACL Name: MGMT_SSH**
- ** Packet flow: Inbound **
- ** Interface: Line VTY 0 15**

| Sequence   Number | Action | Protocol |         Source         | S-Port | Destination | D-Port/ICMP |
|:-----------------:|:------:|:--------:|:----------------------:|:------:|:-----------:|:-----------:|
|         10        | permit |    N/A   |  10.10.99.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         20        | permit |    N/A   |  10.10.30.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         30        | permit |    N/A   |    1.1.1.1 0.0.0..0    |   N/A  |     any     |     N/A     |
|         40        | permit |    N/A   | 172.16.0.0 0.0.255.255 |   N/A  |     any     |     N/A     |
|         50        |  deny  |    N/A   |          any           |   N/A  |     any     |     N/A     |

## **6. NAT**

| Inside   Interface | Outside   Interface | Source   Match | Translation   Type |
|:------------------:|:-------------------:|:--------------:|:------------------:|
|      G0/1-G0/2     |       Dialer0       |     ACL 99     |     Dynamic PAT    |

## **7. DMVPN/GRE Tunne**

| Interface |    Tunnel   IP   |  Tunnel   mode | Tunnel   Source | Tunnel   key | NHRP   Network ID | NHRP   Authentication | OSPF   network type |
|-----------|:----------------:|:--------------:|:---------------:|:------------:|:-----------------:|:---------------------:|:-------------------:|
| Tunnel 0  | 192.168.100.1/24 | GRE multipoint |     Dialer0     |     12345    |         1         |         12345         | Point-to-Multipoint |

## **8. TACACS+**

| TACACS+ server ip |        Server Name / Group       |  Source Interface  |   Key  |
|:-----------------:|:--------------------------------:|:------------------:|:------:|
|    10.10.30.100   | TACACS-SERVER-VLAN30 / TACACS_GR | Loopback0(1.1.1.1) | 123456 |