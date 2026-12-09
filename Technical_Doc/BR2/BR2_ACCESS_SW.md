### BR2_ACCESS_SW
## 1. IP Configuration

| Interface |  VLAN name |   IP/netmask   | Status |    Gateway    | Port   |
|-----------|:----------:|:--------------:|--------|:-------------:|--------|
| VLAN99    | MANAGEMENT | 10.30.99.11/24 |   UP   | 10.30.99.1/24 | Port 6 |

## 2. Port layout

| Port |   1   |  3 |  5 |  7 |
|------|:-----:|:--:|:--:|:--:|
| VLAN |  999  | 10 | 40 |  1 |
| Mode | Trunk | AC | Ac | Ac |

| Port |   2   |  4 |  6 |  8 |
|------|:-----:|:--:|:--:|:--:|
| VLAN |  999  | 20 | 99 |  1 |
| mode | Trunk | Ac | Ac | Ac |

## 3. VLAN configuration

| VLAN ID |  VLAN Name |  Port  |
|:-------:|:----------:|:------:|
|    10   |    STAFF   | Port 3 |
|    20   |     ENG    | Port 4 |
|    30   |   SERVER   |   N/A  |
|    40   |    GUEST   | Port 5 |
|    99   | MANAGEMENT | Port 6 |
|   999   |   NATIVE   |   N/A  |

## 4. ACL Configuiration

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


## 5. DHCP Snooping

| Status |   Vlan   | Option 82 | Trusted ports |   Untrusted Ports  |
|--------|----------|-----------|:-------------:|:------------------:|
| Enable | 10,20,40 | Disable   |     Port 1     | Port 2,3,4,5,6,7,8 |

## 6. DAI

| Status |      Vlan     | Trusted   ports |  Untrusted   Ports |
|--------|:-------------:|:---------------:|:------------------:|
| Enable | Vlan 10,20,40 |      Port 1     | Port 2,3,4,5,6,7.8 |

## 7. TACACS+

| TACACS+ server ip |        Server Name / Group       |     Source Interface    |   Key  |
|:-----------------:|:--------------------------------:|:-----------------------:|:------:|
|    10.10.30.100   | TACACS-SERVER-VLAN30 / TACACS_GR | Vlan99 (10.30.99.11/24) | 123456 |