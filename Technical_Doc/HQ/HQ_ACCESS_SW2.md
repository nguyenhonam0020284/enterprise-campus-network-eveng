### HQ_ACCESS_SW2
## 1. IP configuration

| Interface |  VLAN name |   IP/netmask   | Status |    Gateway    | Port   |
|-----------|:----------:|:--------------:|--------|:-------------:|--------|
| VLAN99    | MANAGEMENT | 10.10.99.14/24 |   UP   | 10.10.99.1/24 | Port 4 |

## 2. Port layout

| Port |   1   |   3   |  5 |  7 |
|------|:-----:|:-----:|:--:|:--:|
| VLAN |  999  |  999  |  1 | 20 |
| Mode | Trunk | Trunk | Ac | Ac |

| Port |   2   |   4   |  6 |  8 |
|------|:-----:|:-----:|:--:|:--:|
| VLAN |  999  |   1   | 10 | 40 |
| mode | Trunk |  Ac   | Ac | Ac |

## 3. STP Configuration

| VLAN ID | STP root primary |
|:-------:|:----------------:|
|    10   |    HQ-CORE-SW1   |
|    20   |    HQ-CORE-SW2   |
|    30   |    HQ-CORE-SW1   |
|    40   |    HQ-CORE-SW2   |
|    99   |    HQ-CORE-SW1   |

## 4. VLAN Configuration

| VLAN ID |  VLAN Name |  Port  |
|:-------:|:----------:|:------:|
|    10   |    STAFF   | Port 6 |
|    20   |     ENG    | Port 7 |
|    30   |   SERVER   |   N/A  |
|    40   |    GUEST   | Port 8 |
|    99   | MANAGEMENT | Port 4 |
|   999   |   NATIVE   |   N/A  |

## 5. DHCP snooping

| Status |   Vlan   | Option 82 | Trusted ports |  Untrusted Ports |
|--------|----------|-----------|:-------------:|:----------------:|
| Enable | 10,20,40 | Disable   |    Port1,2    | Port 3,4,5,6,7,8 |

## 6. DAI

| Status |      Vlan     | Trusted ports |  Untrusted Ports |
|--------|:-------------:|:-------------:|:----------------:|
| Enable | Vlan 10,20,40 |    Port 1,2   | Port 3,4,5,6,7.8 |

## 7. TACACS+

| TACACS+ server ip |        Server Name / Group       |     Source Interface    |   Key  |
|:-----------------:|:--------------------------------:|:-----------------------:|:------:|
|    10.10.30.100   | TACACS-SERVER-VLAN30 / TACACS_GR | Vlan99 (10.10.99.14/24) | 123456 |
