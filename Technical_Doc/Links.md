### ISP

| Number | Device name | Local interface | Connected to device |
|:------:|:-----------:|:---------------:|:-------------------:|
|        |             |       G0/0      |      HQ_EDGE_R1     |
|    1   |    ISP-R1   |       G0/1      |     BR1_EDGE_R1     |
|        |             |       G0/2      |     BR2_EDGE_R2     |

### HQ

| Number |  Device name  | Local interface | Connected to device |
|:------:|:-------------:|:---------------:|:-------------------:|
|    1   |   HQ_EDGE_R1  |       G0/0      |         ISP         |
|        |               |       G0/1      |     HQ_CORE_SW2     |
|        |               |       G0/2      |     HQ_CORE_SW1     |
|        |               |                 |                     |
|    2   |  HQ_CORE_SW1  |       G0/0      |      HQ_EDGE_R1     |
|        |               |       G0/1      |    HQ_ACCESS_SW2    |
|        |               |       G0/2      |    HQ_ACCESS_SW1    |
|        |               |       G0/3      |        SERVER       |
|        |               |       G1/0      |     HQ_CORE_SW2     |
|        |               |       G1/1      |     HQ_CORE_SW2     |
|        |               |                 |                     |
|    3   |  HQ_CORE_SW2  |       G0/0      |      HQ-EDGE-R1     |
|        |               |       G0/1      |    HQ_ACCESS_SW2    |
|        |               |       G0/2      |    HQ_ACCESS_SW1    |
|        |               |       G1/1      |     HQ_CORE_SW1     |
|        |               |       G1/0      |     HQ_CORE_SW1     |
|        |               |                 |                     |
|        |               |                 |                     |
|    4   | HQ_ACCESS_SW1 |       G0/0      |     HQ_CORE_SW2     |
|        |               |       G0/1      |     HQ_CORE_SW1     |
|        |               |       G0/2      |       HQ_AP_1       |
|        |               |       G1/1      |  user_vlan_10_HQ_1  |
|        |               |       G1/2      |  user_vlan_20_HQ_1  |
|        |               |       G1/3      |  user_vlan_40_HQ_1  |
|        |               |                 |                     |
|    5   | HQ_ACCESS_SW2 |       G0/0      |     HQ_CORE_SW2     |
|        |               |       G0/1      |     HQ_CORE_SW1     |
|        |               |       G0/2      |       HQ_AP_1       |
|        |               |       G1/1      |  user_vlan_10_HQ_2  |
|        |               |       G1/2      |  user_vlan_20_HQ_2  |
|        |               |       G1/3      |  user_vlan_40_HQ_2  |

### BR1

| Number |  Device name  | Local interface | Connected to device |
|:------:|:-------------:|:---------------:|:-------------------:|
|    1   |  BR1_EDGE_R1  |       G0/0      |         ISP         |
|        |               |       G0/1      |    BR1_ACCESS_SW1   |
|        |               |                 |                     |
|    2   | BR1_ACCES_SW1 |       G0/0      |     BR1_EDGE_R1     |
|        |               |       G0/1      |        BR1_AP       |
|        |               |       G0/2      |   user_vlan_10_br1  |
|        |               |       G0/3      |   user_vlan_20_br1  |
|        |               |       G1/0      |   user_vlan_40_br1  |

### BR2

| Number |  Device name  | Local interface | Connected to device |
|:------:|:-------------:|:---------------:|:-------------------:|
|    1   |  BR2_EDGE_R1  |       G0/0      |         ISP         |
|        |               |       G0/1      |    BR2_ACCESS_SW1   |
|        |               |                 |                     |
|    1   | BR2_ACCES_SW1 |       G0/0      |     BR2_EDGE_R1     |
|        |               |       G0/1      |        BR2_AP       |
|        |               |       G0/2      |   user_vlan_10_br2  |
|        |               |       G0/3      |   user_vlan_20_br2  |
|        |               |       G1/0      |   user_vlan_10_br2  |