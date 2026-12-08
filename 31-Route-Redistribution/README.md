
# Lab 31 – Route Redistribution (OSPF & EIGRP)

## Lab Overview

This lab demonstrates bidirectional route redistribution
between OSPF and EIGRP routing domains using Cisco IOS.

R2 operates as the redistribution router, allowing
communication between two different routing protocols.

## Lab Objectives

- Configure OSPF Area 0.
- Configure EIGRP AS 100.
- Establish routing protocol adjacencies.
- Implement bidirectional route redistribution.
- Configure EIGRP seed metrics.
- Redistribute connected networks.
- Verify internal and external routing entries.
- Troubleshoot inter-protocol connectivity.
- Verify end-to-end communication.

## Network Topology

R1 --- R2 --- SW1 --- R3

- R1: OSPF router
- R2: Redistribution router
- R3: EIGRP router
- SW1: Layer 2 switch

## IP Addressing

| Router | Interface | IP Address |
|--------|-----------|------------|
| R1 | Loopback0 | 192.168.1.1/28 |
| R1 | Serial0/0 | 192.168.1.33/30 |
| R2 | Loopback0 | 192.168.1.17/28 |
| R2 | Serial0/0 | 192.168.1.34/30 |
| R2 | FastEthernet0/0 | 192.168.1.49/28 |
| R3 | FastEthernet0/0 | 192.168.1.50/28 |
| R3 | Loopback0 | 192.168.1.65/28 |

## R1 – OSPF Configuration

```cisco
router ospf 1
 network 192.168.1.0 0.0.0.15 area 0
 network 192.168.1.32 0.0.0.3 area 0
```

## R2 – OSPF Configuration

```cisco
router ospf 1
 network 192.168.1.32 0.0.0.3 area 0
 network 192.168.1.16 0.0.0.15 area 0
```

## R2 – EIGRP Configuration

```cisco
router eigrp 100
 network 192.168.1.48 0.0.0.15
 passive-interface Serial0/0
```

## R3 – EIGRP Configuration

```cisco
router eigrp 100
 network 192.168.1.48 0.0.0.15
 network 192.168.1.64 0.0.0.15
```

## Bidirectional Route Redistribution on R2

### Redistribute OSPF into EIGRP

```cisco
router eigrp 100
 redistribute ospf 1 metric 10000 100 255 1 1500
```

### Redistribute EIGRP into OSPF

```cisco
router ospf 1
 redistribute eigrp 100 subnets
 redistribute connected subnets
```

## EIGRP Seed Metric

| Parameter | Value |
|-----------|-------|
| Bandwidth | 10000 Kbps |
| Delay | 1000 microseconds |
| Reliability | 255 |
| Load | 1 |
| MTU | 1500 bytes |

## Verification Commands

```cisco
show ip route
show ip route ospf
show ip route eigrp
show ip ospf neighbor
show ip eigrp neighbors
show ip protocols
show ip eigrp topology
ping 192.168.1.65
```

## Routing Table Analysis

| Route Code | Description | AD |
|------------|-------------|----|
| O | OSPF Internal | 110 |
| O E2 | OSPF External Type 2 | 110 |
| D | EIGRP Internal | 90 |
| D EX | EIGRP External | 170 |

## Troubleshooting

Before redistribution, R1 could not reach the R3
loopback address 192.168.1.65.

The OSPF and EIGRP routing domains did not exchange
routes with each other.

Bidirectional redistribution was configured on R2
to resolve the connectivity issue.

## Verification Results

- OSPF adjacency established successfully.
- EIGRP adjacency established successfully.
- R1 received EIGRP routes as O E2.
- R3 received OSPF routes as D EX.
- Ping success rate before redistribution: 0%.
- Ping success rate after redistribution: 100%.

## Skills Demonstrated

- Cisco IOS Configuration
- OSPF and EIGRP
- Bidirectional Route Redistribution
- EIGRP Seed Metrics
- Administrative Distance
- VLSM and Wildcard Masks
- External Route Analysis
- Network Troubleshooting
- End-to-End Connectivity Verification

## Conclusion

Successfully implemented and verified bidirectional
route redistribution between OSPF and EIGRP routing
domains, achieving end-to-end network connectivity.
