### HQ_ACCESS_SW1
## 1. IP configuration

|   IP/netmask   | Status |    Gateway    | Port   |
|:--------------:|--------|:-------------:|--------|
| 10.10.99.13/24 |   UP   | 10.10.99.1/24 | Port 4 |

## 2. Port layout

| Port |   1   |   3   |  5 |  7 |
|------|:-----:|:-----:|:--:|:--:|
| VLAN |  999  |  999  |  1 | 20 |
| Mode | Trunk | Trunk | Ac | Ac |

| Port |   2   |   4   |  6 |  8 |
|------|:-----:|:-----:|:--:|:--:|
| VLAN |  999  |   1   | 10 | 40 |
| mode | Trunk |  Ac   | Ac | Ac |