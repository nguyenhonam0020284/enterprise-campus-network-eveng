
### BR2_EDGE_R1
## 1. IP Configuration

|      Interface     |    IP/Netmask    | Status |
|:------------------:|:----------------:|:------:|
|      Loopback0     |    3.3.3.3/32    |   up   |
|   GigaEthernet0/0  |        N/A       |   up   |
|   GigaEthernet0/1  |        N/A       |   up   |
| GigaEthernet0/1.10 |   10.30.10.1/24  |   up   |
| GigaEthernet0/1.20 |   10.30.20.1/24  |   up   |
| GigaEthernet0/1.40 |   10.30.40.1/24  |   up   |
| GigaEthernet0/1.99 |   10.30.99.1/24  |   up   |
|   GigaEthernet0/2  |        N/A       |  Down  |
|   GigaEthernet0/3  |        N/A       |  Down  |
|       Dialer0      |    Negotiated    |   up   |
|       Tunnel0      | 192.168.100.1/24 |   up   |

## 2. PPPOE Configuraiton

|    Parameter   |       Value       | Interface |
|:--------------:|:-----------------:|:---------:|
|  PPPOE Client  |       Enable      |    G0/0   |
|   Dialer pool  |         1         |  dialer0  |
|  Encapsulation |        PPP        |  dialer0  |
|  IP Addressing |     Negotiated    |  dialer0  |
| Authentication | Usename:BR_Router |  dialer0  |
|                |  Password:   123  |  dialer0  |

## 3. OSPF Configuration

| Process ID | Router   ID |     Network    | Wildcard   mask | Area | Default   Information Originate |
|:----------:|:-----------:|:--------------:|:---------------:|:----:|:-------------------------------:|
|      1     |   3.3.3.3   |     3.3.3.3    |     0.0.0.0     |   0  |              Enable             |
|      1     |   3.3.3.3   |    10.30.0.0   |   0.0.255.255   |   0  |              Enable             |
|      1     |   3.3.3.3   | 192.168.100.0  |    0.0.0.255    |   0  |              Enable             |

## 4. Stactic route configuration

| Destination   Prefix |   Mask  | Next-hop |
|:--------------------:|:-------:|:--------:|
|        0.0.0.0       | 0.0.0.0 |  Dialer0 |

## 5. ACL Configuration

- **ACL mode: Standard**
- **ACL name: 99**
- **Packet Flow: N/A**
- **Interface: N/A**

| Sequence   Number | Action | Protocol |        Source        | S-Port | Destination | D-Port/ICMP | option |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:-----------:|:-----------:|:------:|
|         10        |  deny  |    IP    | 10.30.99.0 0.0.0.255 |   N/A  |     any     |     N/A     |   --   |
|         20        | permit |    IP    |         any          |   N/A  |     any     |     N/A     |   --   |

- **ACL mode: Standard**
- **ACL name: MGMT_SSH**
- **Packet Flow: Inbound**
- **Interface: Line VTY 0 15**

| Sequence   Number | Action | Protocol |         Source         | S-Port | Destination | D-Port/ICMP |
|:-----------------:|:------:|:--------:|:----------------------:|:------:|:-----------:|:-----------:|
|         10        | permit |    N/A   |  10.10.99.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         20        | permit |    N/A   |  10.10.30.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         30        | permit |    N/A   |    1.1.1.1 0.0.0..0    |   N/A  |     any     |     N/A     |
|         40        | permit |    N/A   |      192.168.100.1     |   N/A  |     any     |     N/A     |
|         50        | permit |    N/A   | 172.16.0.0 0.0.255.255 |   N/A  |     any     |     N/A     |
|         60        | permit |    N/A   |  10.30.99.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         70        |  deny  |    N/A   |           any          |   N/A  |     any     |     N/A     |


- **ACL mode: Extended**
- **ACL name: ACL_VLAN_10**
- **Packet Flow: Inbound**
- **Interface: Interface GigaEthernet0/1.10**

| Sequence Number | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |
|:---------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|
|        10       | permit |   ICMP   | 10.30.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |
|        20       | permit |   ICMP   | 10.30.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |
|        30       | permit |   ICMP   | 10.30.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |
|        40       | permit |    TCP   | 10.30.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |
|        50       | permit |    TCP   | 10.30.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |
|        60       | permit |    TCP   | 10.30.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |
|        70       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |
|        80       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |
|        90       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |
|       100       | permit |    UDP   | 10.30.10.0 0.0.0.255 |    --  |     10.10.30.100     |    eq  67   |
|       110       | permit |    UDP   | 10.30.10.0 0.0.0.255 |    --  |     10.10.30.101     |    eq  68   |
|       120       | permit |    TCP   | 10.30.10.0 0.0.0.255 |    --  |     10.10.30.102     |    eq 49    |
|       130       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |
|       140       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |
|       150       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |
|       160       |  deny  |    IP    | 10.30.10.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |
|       170       | permit |    IP    |          any         |    --  |          any         |      --     |


- **ACL mode: Extended**
- **ACL name: ACL_VLAN_20**
- **Packet Flow: Inbound**
- **Interface: Interface GigaEthernet0/1.20**

| Sequence   Number | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |    option   |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|:-----------:|
|         10        | permit |   ICMP   | 10.30.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |      --     |
|         20        | permit |   ICMP   | 10.30.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |      --     |
|         30        | permit |   ICMP   | 10.30.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |      --     |
|         40        | permit |    TCP   | 10.30.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     | established |
|         50        | permit |    TCP   | 10.30.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     | established |
|         60        | permit |    TCP   | 10.30.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     | established |
|         70        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |      --     |
|         80        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |      --     |
|         90        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |      --     |
|        100        | permit |    UDP   | 10.30.20.0 0.0.0.255 |    --  |     10.10.30.100     |    eq  67   |      --     |
|        110        | permit |    UDP   | 10.30.20.0 0.0.0.255 |    --  |     10.10.30.101     |    eq  68   |      --     |
|        120        | permit |    TCP   | 10.30.20.0 0.0.0.255 |    --  |     10.10.30.102     |    eq 49    |      --     |
|        130        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |      --     |
|        140        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |      --     |
|        150        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |      --     |
|        160        |  deny  |    IP    | 10.30.20.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |      --     |
|        170        | permit |    IP    |          any         |    --  |          any         |      --     |      --     |

- **ACL mode: Extended**
- **ACL name: ACL_VLAN_40**
- **Packet Flow: Inbound**
- **Interface: Interface GigaEthernet0/1.40**

| Sequence Number   | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |    option   |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|:-----------:|
|         10        | permit |   ICMP   | 10.30.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |      --     |
|         20        | permit |   ICMP   | 10.30.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |      --     |
|         30        | permit |   ICMP   | 10.30.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |      --     |
|         40        | permit |    TCP   | 10.30.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     | established |
|         50        | permit |    TCP   | 10.30.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     | established |
|         60        | permit |    TCP   | 10.30.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     | established |
|         70        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.20.10.0 0.0.0.255 |      --     |      --     |
|         80        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.20.20.0 0.0.0.255 |      --     |      --     |
|         90        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.10.10.0 0.0.0.255 |      --     |      --     |
|        100        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.10.20.0 0.0.0.255 |             |      --     |
|        110        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.30.10.0 0.0.0.255 |             |      --     |
|        120        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.30.20.0 0.0.0.255 |             |      --     |
|        130        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |      --     |
|        140        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |      --     |
|        150        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |      --     |
|        160        | permit |    UDP   | 10.30.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 67    |      --     |
|        170        | permit |    UDP   | 10.30.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 68    |      --     |
|        180        | permit |    TCP   | 10.30.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 49    |      --     |
|        190        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |      --     |
|        200        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |      --     |
|        210        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |      --     |
|        220        |  deny  |    IP    | 10.30.40.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |      --     |
|        230        | permit |    IP    |          any         |    --  |          any         |      --     |      --     |

- **ACL mode: Extended**
- **ACL name: ACL_VLAN_99**
- **Packet Flow: Inbound**
- **Interface: Interface GigaEthernet0/1.99**

| Sequence   Number | Action | Protocol |        Source        | S-Port |  Destination | D-Port/ICMP | option |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:------------:|:-----------:|:------:|
|         10        | permit |    TCP   | 10.30.99.0 0.0.0.255 |    --  | 10.10.30.100 |    eq 49    |    --  |
|         20        | permit |    IP    |          any         |    --  |      any     |      --     |    --  |

## 6. NAT

| Inside   Interface | Outside   Interface | Source   Match | Translation   Type |
|:------------------:|:-------------------:|:--------------:|:------------------:|
|      G0/1-G0/2     |       Dialer0       |     ACL 99     |     Dynamic PAT    |

## 7. DMVPN/GRE Tunne

| Interface |    Tunnel   IP   |  Tunnel   mode | Tunnel   Source | Tunnel   key | NHRP   Network ID | NHRP   Authentication | OSPF   network type |
|-----------|:----------------:|:--------------:|:---------------:|:------------:|:-----------------:|:---------------------:|:-------------------:|
| Tunnel 0  | 192.168.100.1/24 | GRE multipoint |     Dialer0     |     12345    |         1         |         12345         | Point-to-Multipoint |

## 8. TACACS+

| TACACS+ server ip |        Server Name / Group       |  Source Interface  |   Key  |
|:-----------------:|:--------------------------------:|:------------------:|:------:|
|    10.10.30.100   | TACACS-SERVER-VLAN30 / TACACS_GR | Loopback0(3.3.3.3) | 123456 |
