# Lab 30 – VRF-Lite with GRE over IPsec

## Lab Overview

In this lab, I implemented VRF-Lite with GRE tunneling and IPsec encryption to establish secure and logically isolated communication between two enterprise branch networks over an ISP infrastructure.

EIGRP was used to provide underlay routing, while VRF-specific static routes were configured to provide corporate network connectivity through the encrypted GRE tunnel.

## Lab Objectives

- Configure VRF-Lite on both branch routers.
- Establish a site-to-site GRE tunnel.
- Implement IPsec tunnel protection.
- Separate corporate and global routing tables.
- Configure VRF-specific static routes.
- Verify EIGRP underlay connectivity.
- Troubleshoot routing and connectivity issues.
- Verify IPsec encryption and decryption.
- Test connectivity using ping and traceroute.

## Network Topology

The network consists of:

- One ISP router
- Two branch routers
- Two Layer 2 switches
- Two end-user PCs
- One GRE tunnel protected by IPsec
- One corporate VRF named corponly

## IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| ISP | Fa0/0 | 198.51.100.1/30 |
| ISP | Fa1/0 | 198.51.100.5/30 |
| Branch1 | Fa0/0 | 198.51.100.2/30 |
| Branch1 | Fa1/0 | 192.0.2.1/25 |
| Branch1 | Tunnel0 | 10.10.10.1/30 |
| Branch1 | Loopback0 | 172.16.1.2/32 |
| Branch2 | Fa0/0 | 198.51.100.6/30 |
| Branch2 | Fa1/0 | 192.0.2.129/25 |
| Branch2 | Tunnel0 | 10.10.10.2/30 |
| Branch2 | Loopback0 | 172.16.1.3/32 |

## Technologies Implemented

- VRF-Lite
- GRE Tunneling
- IPsec VPN
- EIGRP
- Static Routing
- Network Segmentation
- Cisco IOS
- ICMP and Traceroute

## Branch1 Configuration

The existing IPsec profile and EIGRP underlay are prerequisites.

```cisco
configure terminal

ip vrf corponly
exit

interface Tunnel0
 ip vrf forwarding corponly
 ip address 10.10.10.1 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 198.51.100.6
 tunnel protection ipsec profile secure-gre
exit

interface FastEthernet1/0
 ip vrf forwarding corponly
 ip address 192.0.2.1 255.255.255.128
exit

no ip route 192.0.2.128 255.255.255.128 10.10.10.2

ip route vrf corponly 192.0.2.128 255.255.255.128 10.10.10.2

end
```

## Branch2 Configuration

```cisco
configure terminal

ip vrf corponly
exit

interface Tunnel0
 ip vrf forwarding corponly
 ip address 10.10.10.2 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 198.51.100.2
 tunnel protection ipsec profile secure-gre
exit

interface FastEthernet1/0
 ip vrf forwarding corponly
 ip address 192.0.2.129 255.255.255.128
exit

no ip route 192.0.2.0 255.255.255.252 10.10.10.1

ip route vrf corponly 192.0.2.0 255.255.255.128 10.10.10.1

end
```

Note: The removal of the original Branch2 global static route is a recommended correction, not a confirmed screenshot result.

## Verification Commands

```cisco
show ip route
show ip vrf
show ip route vrf corponly
show interfaces tunnel 0
show crypto ipsec profile
show crypto ipsec sa
show crypto isakmp sa
```

## VRF Connectivity Verification

```cisco
ping vrf corponly 10.10.10.2
ping vrf corponly 192.0.2.129
```

VRF-aware ping tests achieved a 100% success rate after the required routing configuration.

Global routing table ping tests failed as expected for the tested corporate destinations.

## PC Connectivity Verification

### PC1

```cmd
ping 192.0.2.129
tracert 192.0.2.129
```

Results:

- Successful replies: 5/5
- Packet loss: 0%
- Average latency: 103–104 ms
- First hop: 192.0.2.1
- Second hop: 10.10.10.2

The traceroute demonstrated connectivity through the GRE tunnel to the remote branch router.

### PC2

```cmd
ping 192.0.2.2
ping 198.51.100.2
```

Results:

- Ping to 192.0.2.2: Failed
- Ping to 198.51.100.2: Successful
- WAN destination packet loss: 0%

The failed corporate destination test requires additional investigation. Complete PC-to-PC connectivity has not yet been verified.

## IPsec Verification

| Parameter | Result |
|---|---|
| IPsec Profile | secure-gre |
| Transform Set | set_1 |
| Encryption | 3DES |
| Integrity | MD5-HMAC |
| SA Lifetime | 3600 seconds |
| Encrypted Packets | 23 |
| Decrypted Packets | 23 |
| Send Errors | 0 |
| Receive Errors | 0 |

The IPsec counters demonstrated encrypted and decrypted traffic across the tunnel.

## Troubleshooting

During this lab, I identified and investigated the following issues:

- Global routing table connectivity failures.
- Missing VRF-specific static routes.
- Incorrect subnet mask on a Branch2 static route.
- Interface IP address removal after VRF assignment.
- Unsuccessful PC2 connectivity to a corporate destination.

I restored interface IP addresses after assigning the VRF and configured VRF-specific static routes to establish connectivity between branch routers.

## Production Security Considerations

The lab uses legacy 3DES and MD5 algorithms for educational purposes. Modern enterprise deployments should use supported secure alternatives such as IKEv2 and AES-GCM.

## Skills Demonstrated

- Enterprise Network Design
- Network Virtualization
- VRF-Lite Implementation
- Secure WAN Connectivity
- GRE and IPsec Integration
- Routing Table Analysis
- Network Troubleshooting
- VPN Verification
- Cisco IOS Configuration

## Lab Screenshots

Thirteen screenshots document the network topology, router configurations, routing tables, IPsec verification, VRF isolation, troubleshooting, and end-user connectivity tests.

## Conclusion

This lab demonstrated VRF-Lite integration with GRE over IPsec to provide logically isolated and encrypted inter-branch communication.

VRF-aware router connectivity and PC1-to-remote-router connectivity were successfully verified. Additional troubleshooting is required to confirm complete PC-to-PC connectivity.

## Author

CCNP Enterprise Hands-on Lab Portfolio
