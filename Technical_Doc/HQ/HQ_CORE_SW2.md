### HQ_CORE_SW2
## 1.Port layout

| Port |   1   |   3   |   5   |  7 |
|------|:-----:|:-----:|:-----:|:--:|
| VLAN |  N/A  |  999  |  999  | 99 |
| Mode | Route | Trunk | Trunk | Ac |
| Port |   2   |   4   |   6   |  8 |
| VLAN |  999  |   30  |  999  |  1 |
| mode | Trunk | Trunk |   AC  | Ac |

## 2.EthernetChannel Configuration

| Group |   port   | Group mode | Protocal | Vlan |
|:-----:|:--------:|:----------:|:--------:|:----:|
|   1   | port 5-6 |      1     |   LACP   |   1  |

## 3.VTP Configuration

| VTP Operating Mode | VTP Domain Name | VTP   Password |
|:------------------:|:---------------:|:--------------:|
|       Server       |        G1       |       123      |

## 4. VLAN Configuration

| VLAN ID |  VLAN Name |  Port  |
|:-------:|:----------:|:------:|
|    10   |    STAFF   |   N/A  |
|    20   |     ENG    |   N/A  |
|    30   |   SERVER   |   N/A  |
|    40   |    GUEST   |   N/A  |
|    99   | Management | Port 7 |
|   999   |   Native   |   N/A  |

## 5.STP Congiuration

| VLAN ID | STP root primary |
|:-------:|:----------------:|
|    10   |    HQ-CORE-SW1   |
|    20   |    HQ-CORE-SW2   |
|    30   |    HQ-CORE-SW1   |
|    40   |    HQ-CORE-SW2   |
|    99   |    HQ-CORE-SW1   |

## 6. IP Configuration

|     Interface    | Vlan   name |   IP/Netmask   | Status |  Port  |
|:----------------:|:-----------:|:--------------:|:------:|:------:|
| Interface Vlan10 |    STAFF    |  10.10.10.2/24 |   UP   |   N/A  |
| Interface Vlan20 |     ENG     |  10.10.20.2/24 |   UP   |   N/A  |
| Interface Vlan30 |    SERVER   |  10.10.30.2/24 |   UP   |   N/A  |
| Interface Vlan40 |    GUEST    |  10.10.40.2/24 |   UP   |   N/A  |
| Interface Vlan99 |  MANAGEMENT | 10.10.99.11/24 |   UP   | Port 7 |
|  Interface G0/0  |     N/A     |  172.16.2.2/24 |   UP   | Port 1 |

## 7. ACL Configuration
- **ACL mode: Standard **
- **ACL name: MGMT_SSH**
- **Packet Flow: Inbound**
- **Interface: Line VTY 0 15**

| Sequence   Number | Action | Protocol |         Source         | S-Port | Destination | D-Port/ICMP |
|:-----------------:|:------:|:--------:|:----------------------:|:------:|:-----------:|:-----------:|
|         10        | permit |    N/A   |  10.10.99.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         20        | permit |    N/A   |  10.10.30.0 0.0.0.255  |   N/A  |     any     |     N/A     |
|         30        | permit |    N/A   |    1.1.1.1 0.0.0..0    |   N/A  |     any     |     N/A     |
|         40        | permit |    N/A   | 172.16.0.0 0.0.255.255 |   N/A  |     any     |     N/A     |
|         50        |  deny  |    N/A   |          any           |   N/A  |     any     |     N/A     |

- **ACL mode: Extended**
- **ACL name: ACL_VLAN_10**
- **Packet Flow: Inbound**
- **Interface: Interface VLAN 10**

| Sequence   Number | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |    option   |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|:-----------:|
|         10        | permit |   ICMP   | 10.10.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |      --     |
|         20        | permit |   ICMP   | 10.10.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |      --     |
|         30        | permit |   ICMP   | 10.10.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |      --     |
|         40        | permit |    TCP   | 10.10.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     | established |
|         50        | permit |    TCP   | 10.10.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     | established |
|         60        | permit |    TCP   | 10.10.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     | established |
|         70        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |      --     |
|         80        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |      --     |
|         90        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |      --     |
|        100        | permit |    UDP   | 10.10.10.0 0.0.0.255 |    --  |     10.10.30.100     |    eq  67   |      --     |
|        110        | permit |    UDP   | 10.10.10.0 0.0.0.255 |    --  |     10.10.30.101     |    eq  68   |      --     |
|        120        | permit |    TCP   | 10.10.10.0 0.0.0.255 |    --  |     10.10.30.102     |    eq 49    |      --     |
|        130        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |      --     |
|        140        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |      --     |
|        150        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |      --     |
|        160        |  deny  |    IP    | 10.10.10.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |      --     |
|        170        | permit |    IP    |          any         |    --  |          any         |      --     |      --     |


- **ACL mode: Extended**
- **ACL name: ACL_VLAN_20**
- **Packet Flow: Inbound**
- **Interface: Interface VLAN 20**

| Sequence   Number | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |    option   |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|:-----------:|
|         10        | permit |   ICMP   | 10.10.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |      --     |
|         20        | permit |   ICMP   | 10.10.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |      --     |
|         30        | permit |   ICMP   | 10.10.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |      --     |
|         40        | permit |    TCP   | 10.10.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     | established |
|         50        | permit |    TCP   | 10.10.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     | established |
|         60        | permit |    TCP   | 10.10.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     | established |
|         70        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |      --     |
|         80        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |      --     |
|         90        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |      --     |
|        100        | permit |    UDP   | 10.10.20.0 0.0.0.255 |    --  |     10.10.30.100     |    eq  67   |      --     |
|        110        | permit |    UDP   | 10.10.20.0 0.0.0.255 |    --  |     10.10.30.101     |    eq  68   |      --     |
|        120        | permit |    TCP   | 10.10.20.0 0.0.0.255 |    --  |     10.10.30.102     |    eq 49    |      --     |
|        130        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |      --     |
|        140        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |      --     |
|        150        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |      --     |
|        160        |  deny  |    IP    | 10.10.20.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |      --     |
|        170        | permit |    IP    |          any         |    --  |          any         |      --     |      --     |

- **ACL mode: Extended**
- **ACL name: ACL_VLAN_40**
- **Packet Flow: Inbound**
- **Interface: Interface VLAN 40**

| Sequence   Number | Action | Protocol |        Source        | S-Port |      Destination     | D-Port/ICMP |    option   |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:--------------------:|:-----------:|:-----------:|
|         10        | permit |   ICMP   | 10.10.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |  echo-reply |      --     |
|         20        | permit |   ICMP   | 10.10.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |  echo-reply |      --     |
|         30        | permit |   ICMP   | 10.10.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |  echo-reply |      --     |
|         40        | permit |    TCP   | 10.10.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     | established |
|         50        | permit |    TCP   | 10.10.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     | established |
|         60        | permit |    TCP   | 10.10.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     | established |
|         70        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.20.10.0 0.0.0.255 |      --     |      --     |
|         80        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.20.20.0 0.0.0.255 |      --     |      --     |
|         90        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.10.10.0 0.0.0.255 |      --     |      --     |
|        100        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.10.20.0 0.0.0.255 |             |      --     |
|        110        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.30.10.0 0.0.0.255 |             |      --     |
|        120        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.30.20.0 0.0.0.255 |             |      --     |
|        130        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.20.99.0 0.0.0.255 |      --     |      --     |
|        140        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.10.99.0 0.0.0.255 |      --     |      --     |
|        150        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.30.99.0 0.0.0.255 |      --     |      --     |
|        160        | permit |    UDP   | 10.10.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 67    |      --     |
|        170        | permit |    UDP   | 10.10.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 68    |      --     |
|        180        | permit |    TCP   | 10.10.40.0 0.0.0.255 |    --  |     10.10.30.100     |    eq 49    |      --     |
|        190        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  | 10.10.30.0 0.0.0.255 |      --     |      --     |
|        200        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  |        2.2.2.2       |      --     |      --     |
|        210        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  |        1.1.1.1       |      --     |      --     |
|        220        |  deny  |    IP    | 10.10.40.0 0.0.0.255 |    --  |        3.3.3.3       |      --     |      --     |
|        230        | permit |    IP    |          any         |    --  |          any         |      --     |      --     |

- **ACL mode: Extended**
- **ACL name: ACL_VLAN_40**
- **Packet Flow: Inbound**
- **Interface: Interface VLAN 40**

| Sequence   Number | Action | Protocol |        Source        | S-Port |  Destination | D-Port/ICMP | option |
|:-----------------:|:------:|:--------:|:--------------------:|:------:|:------------:|:-----------:|:------:|
|         10        | permit |    TCP   | 10.10.99.0 0.0.0.255 |    --  | 10.10.30.100 |    eq 49    |    --  |
|         20        | permit |    IP    |          any         |    --  |      any     |      --     |    --  |

## 8. HSRP

| Interface | Group | Virtual   IP | Priority | Local State | Preempt |
|:---------:|:-----:|:------------:|:--------:|:-----------:|:-------:|
|   Vlan10  |   10  |  10.10.10.1  |    100   |   Standby   | Enabled |
|   Vlan20  |   20  |  10.10.20.1  |    110   |   Active    | Enabled |
|   Vlan30  |   30  |  10.10.30.1  |    100   |    Standby  | Enabled |
|   Vlan40  |   40  |  10.10.40.1  |    110   |   Active    | Enabled |
|   Vlan99  |   99  |  10.10.99.1  |    100   |    Standby  | Enabled |

## 9. OSPF Congiguration

| Process ID | Router   ID |   Network  | Wildcard   mask | Area |
|:----------:|:-----------:|:----------:|:---------------:|:----:|
|      1     | 10.10.99.12 |  10.10.0.0 |   0.0.255.255   |   0  |
|      1     | 10.10.99.12 | 172.16.1.0 |    0.0.0.255    |   0  |
|      1     | 10.10.99.12 | 172.16.2.0 |    0.0.0.255    |   0  |

## 10. TACACS+

| TACACS+ server ip |        Server Name / Group       |     Source Interface    |   Key  |
|:-----------------:|:--------------------------------:|:-----------------------:|:------:|
|    10.10.30.100   | TACACS-SERVER-VLAN30 / TACACS_GR | VLAN 99(10.10.99.12/24) | 123456 |
