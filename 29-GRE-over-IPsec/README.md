# Lab 29 – GRE over IPsec with OSPF Dynamic Routing

## 1. Lab Overview

This lab demonstrates the implementation of a secure GRE over IPsec tunnel between two branch offices across an intermediate HQ network.

GRE provides logical point-to-point connectivity and supports dynamic routing protocols, while IPsec provides encryption, authentication, and traffic protection.

OSPF is implemented over the GRE tunnel, while EIGRP provides underlying WAN reachability.

## 2. Lab Objectives

- Configure point-to-point GRE tunneling.
- Establish connectivity between two branch networks.
- Implement OSPF Area 0 over the GRE tunnel.
- Verify EIGRP underlay routing.
- Configure IKEv1/ISAKMP Phase 1 policies.
- Configure pre-shared key authentication.
- Configure IPsec Phase 2 transform sets.
- Create and apply IPsec protection profiles.
- Verify IPsec encryption and decryption.
- Validate bidirectional connectivity.
- Troubleshoot GRE, OSPF, and IPsec operations.

## 3. Network Topology

PC1 --- Branch1 --- HQ --- Branch2 --- PC2

Branch1 ===== GRE over IPsec ===== Branch2

- Underlay routing: EIGRP
- Overlay routing: OSPF Area 0
- Tunnel interface: Tunnel0
- Tunnel protection: IPsec

## 4. IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| Branch1 | FastEthernet0/0 | 198.51.100.2/30 |
| Branch1 | FastEthernet1/0 | 192.0.2.1/25 |
| Branch1 | Loopback0 | 172.16.1.2/32 |
| Branch1 | Tunnel0 | 10.10.10.1/30 |
| HQ | WAN toward Branch1 | 198.51.100.1/30 |
| HQ | WAN toward Branch2 | 198.51.100.5/30 |
| Branch2 | FastEthernet0/0 | 198.51.100.6/30 |
| Branch2 | FastEthernet1/0 | 192.0.2.129/25 |
| Branch2 | Loopback0 | 172.16.1.3/32 |
| Branch2 | Tunnel0 | 10.10.10.2/30 |

## 5. Branch1 GRE Tunnel Configuration

```cisco
configure terminal
interface Tunnel0
 ip address 10.10.10.1 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 198.51.100.6
exit
```

![Branch1 GRE Configuration](IMG_9996.jpeg)

## 6. Branch2 GRE Tunnel Configuration

```cisco
configure terminal
interface Tunnel0
 ip address 10.10.10.2 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 198.51.100.2
exit
```

![Branch2 GRE Configuration](IMG_0001.jpeg)

## 7. OSPF Dynamic Routing Configuration

### Branch1

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.3 area 0
 network 192.0.2.0 0.0.0.127 area 0
exit
```

### Branch2

```cisco
router ospf 1
 router-id 2.2.2.2
 network 10.10.10.0 0.0.0.3 area 0
 network 192.0.2.128 0.0.0.127 area 0
exit
```

OSPF establishes neighbor adjacency over Tunnel0 and exchanges branch LAN routing information.

## 8. IKEv1 / ISAKMP Phase 1 Configuration

The following policy is configured on both branch routers.

```cisco
crypto isakmp policy 1
 encryption 3des
 hash md5
 authentication pre-share
 group 1
exit
```

| Parameter | Configuration |
|---|---|
| Policy priority | 1 |
| Encryption | 3DES |
| Hashing | MD5 |
| Authentication | Pre-shared key |
| Diffie-Hellman | Group 1 |
| Default lifetime | 86400 seconds |

### Branch1 Phase 1 Verification

![Branch1 ISAKMP Policy](IMG_9997.jpeg)

### Branch2 Phase 1 Verification

![Branch2 ISAKMP Policy](IMG_0002.jpeg)

## 9. Pre-Shared Key Configuration

### Branch1

```cisco
crypto isakmp key LAB_KEY address 198.51.100.6
```

### Branch2

```cisco
crypto isakmp key LAB_KEY address 198.51.100.2
```

LAB_KEY is a documentation placeholder. Both routers must use matching pre-shared keys.

## 10. IPsec Phase 2 Configuration

The following transform set is configured on both routers.

```cisco
crypto ipsec transform-set set_1 esp-3des esp-md5-hmac
```

- ESP provides IPsec traffic protection.
- 3DES provides encryption.
- MD5-HMAC provides integrity and authentication.
- The transform set operates in tunnel mode.

## 11. IPsec Profile Configuration

Configured on both branch routers:

```cisco
crypto ipsec profile secure-gre
 set transform-set set_1
exit
```

## 12. Apply IPsec Protection to GRE Tunnel

Configured on both branch routers:

```cisco
interface Tunnel0
 tunnel protection ipsec profile secure-gre
exit
end
```

### Branch1 IPsec Configuration

![Branch1 IPsec Profile](IMG_9998.jpeg)

### Branch2 IPsec Configuration

![Branch2 IPsec Profile](IMG_0003.jpeg)

## 13. Verification Commands

```cisco
show ip interface brief
show interfaces tunnel 0
show ip route
show ip route ospf
show ip ospf neighbor
show crypto isakmp policy
show crypto isakmp sa
show crypto ipsec transform-set
show crypto ipsec sa
show ip nat translations
```

## 14. Branch1 IPsec Verification

![Branch1 IPsec SA Verification](IMG_9999.jpeg)

Observed results:

- Packets encapsulated: 33
- Packets encrypted: 33
- Packets decapsulated: 33
- Packets decrypted: 33
- Send errors: 0
- Receive errors: 0

## 15. Branch2 IPsec Verification

![Branch2 IPsec SA Verification](IMG_0004.jpeg)

Observed results:

- Packets encapsulated: 41
- Packets encrypted: 41
- Packets decapsulated: 41
- Packets decrypted: 41
- Send errors: 0
- Receive errors: 0

The packet counters demonstrate bidirectional IPsec encryption and decryption in the lab environment.

## 16. PC1 Connectivity Verification

```cmd
ping 192.0.2.129
tracert 192.0.2.129
```

![PC1 Connectivity Verification](IMG_0005.jpeg)

Results:

- Packets sent: 5
- Packets received: 5
- Packet loss: 0%
- Local gateway: 192.0.2.1
- Remote tunnel hop: 10.10.10.2

## 17. PC2 Connectivity Verification

```cmd
ping 192.0.2.1
tracert 192.0.2.1
```

![PC2 Connectivity Verification](IMG_0006.jpeg)

Results:

- Packets sent: 5
- Packets received: 5
- Packet loss: 0%
- Local gateway: 192.0.2.129
- Remote tunnel hop: 10.10.10.1

## 18. Troubleshooting Methodology

### GRE Tunnel Troubleshooting

- Verify WAN endpoint reachability.
- Verify tunnel source and destination.
- Verify tunnel IP addressing.
- Verify EIGRP underlay routes.
- Check for recursive routing.

### OSPF Troubleshooting

- Verify OSPF area configuration.
- Verify wildcard masks.
- Verify unique router IDs.
- Verify neighbor adjacency.
- Confirm remote LAN route availability.

### IPsec Troubleshooting

- Verify matching ISAKMP policies.
- Verify matching pre-shared keys.
- Verify peer IP addresses.
- Verify matching IPsec transform sets.
- Verify IPsec profile attachment.
- Monitor encryption and decryption counters.
- Check IPsec send and receive errors.

During implementation, the OSPF adjacency temporarily transitioned from FULL to DOWN after IPsec protection was applied on Branch1.

After both branch routers were configured, OSPF adjacency returned to FULL.

## 19. Final Lab Results

| Verification | Result |
|---|---|
| EIGRP underlay routes | Verified |
| GRE tunnel operation | Verified |
| OSPF neighbor adjacency | FULL |
| IPsec encapsulation | Successful |
| IPsec encryption | Successful |
| IPsec decryption | Successful |
| IPsec send/receive errors | 0 |
| PC1 to Branch2 LAN gateway | Successful |
| PC2 to Branch1 LAN gateway | Successful |
| ICMP packet loss | 0% |

## 20. Production Security Considerations

This lab uses legacy cryptographic algorithms for educational and simulation purposes.

For modern production environments, stronger security mechanisms should be considered:

- IKEv2
- AES-256 or AES-GCM
- SHA-256 or stronger where applicable
- Diffie-Hellman Group 14 or stronger
- Perfect Forward Secrecy
- Secure key management

## 21. Technical Skills Demonstrated

- Cisco IOS Configuration
- GRE Tunneling
- Site-to-Site VPN
- IPsec Architecture
- IKEv1 / ISAKMP
- Pre-Shared Key Authentication
- IPsec Transform Sets
- IPsec Protection Profiles
- OSPF Dynamic Routing
- EIGRP Underlay Routing
- WAN Connectivity
- Network Security
- VPN Troubleshooting
- Routing and Connectivity Verification

## 22. Conclusion

Successfully implemented and verified GRE over IPsec connectivity between two branch offices.

The lab demonstrates the integration of EIGRP underlay routing, OSPF overlay routing, GRE encapsulation, and IPsec traffic protection.

Bidirectional connectivity was verified through ICMP and traceroute testing, while IPsec packet counters confirmed encryption and decryption with zero reported send or receive errors.

---

**Lab Number:** 29

**Technology:** GRE over IPsec

**Level:** CCNP – Intermediate

**Category:** Enterprise Networking, WAN and Network Security

**Status:** Successfully Configured and Verified
