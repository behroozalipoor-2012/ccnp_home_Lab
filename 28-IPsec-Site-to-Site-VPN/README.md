# Lab 28 - IPsec Site-to-Site VPN Configuration

## Lab Overview

This lab demonstrates the configuration and verification of a policy-based IPsec Site-to-Site VPN between two remote networks using Cisco IOS routers.

The objective is to establish encrypted communication between two geographically separated networks using IKEv1, pre-shared key authentication, IPsec transform sets, extended ACLs, crypto maps, and RIPv2 routing.

## Lab Objectives

- Configure IPv4 addressing on four Cisco routers.
- Configure RIPv2 dynamic routing.
- Configure IKE Phase 1 policies.
- Configure pre-shared key authentication.
- Define interesting traffic using extended ACLs.
- Configure IPsec Phase 2 transform sets.
- Configure and apply crypto maps.
- Verify bidirectional network connectivity.
- Verify IPsec encryption and decryption.
- Troubleshoot VPN connectivity.

## Network Topology

![Network Topology](IMG_9994.jpeg)

## IP Addressing Table

| Router | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| P1R1 | Fa0/0 | 10.2.2.1 | 255.255.255.0 |
| P1R1 | S0/1 | 10.1.1.1 | 255.255.255.0 |
| P1R2 | S0/0 | 10.1.1.2 | 255.255.255.0 |
| P2R1 | Fa0/0 | 10.2.2.2 | 255.255.255.0 |
| P2R1 | S0/1 | 10.1.2.1 | 255.255.255.0 |
| P2R2 | S0/0 | 10.1.2.2 | 255.255.255.0 |

## VPN Configuration Parameters

| Parameter | Value |
|-----------|-------|
| VPN Type | Site-to-Site IPsec |
| IKE Version | IKEv1 |
| Local Network | 10.1.1.0/24 |
| Remote Network | 10.1.2.0/24 |
| Local Peer | 10.2.2.1 |
| Remote Peer | 10.2.2.2 |
| Encryption | DES |
| Hashing | MD5 |
| Authentication | Pre-shared Key |
| Diffie-Hellman | Group 1 |
| Transform Set | set_1 |
| IPsec Mode | Tunnel |
| Crypto Map | crypto_map |
| Access List | 110 |
| IKE Lifetime | 86400 seconds |
| IPsec Lifetime | 3600 seconds |

## Step 1 - Interface Configuration

Configured IPv4 addresses on FastEthernet and Serial interfaces according to the network topology.

### P1R1 Configuration

```cisco
hostname P1R1

interface FastEthernet0/0
 ip address 10.2.2.1 255.255.255.0
 no shutdown

interface Serial0/1
 ip address 10.1.1.1 255.255.255.0
 clock rate 100000
 no shutdown
```

![Interface Configuration](IMG_9986.jpeg)

## Step 2 - RIPv2 Configuration

Configured RIPv2 to provide routing between the networks.

```cisco
router rip
 version 2
 network 10.0.0.0
```

![RIPv2 Configuration](IMG_9987.jpeg)

## Step 3 - IKE Phase 1 Configuration

Configured the ISAKMP policy to define encryption, hashing, authentication, and Diffie-Hellman parameters.

```cisco
crypto isakmp policy 1
 encryption des
 hash md5
 authentication pre-share
 group 1
 exit

crypto isakmp key <LAB-KEY> address 10.2.2.2
```

The pre-shared key is represented by a placeholder in this documentation.

## Step 4 - Interesting Traffic Configuration

Configured an extended ACL to identify traffic that should be protected by IPsec.

```cisco
access-list 110 permit ip 10.1.1.0 0.0.0.255 10.1.2.0 0.0.0.255
```

![IKE and ACL Configuration](IMG_9988.jpeg)

## Step 5 - IKE Phase 2 Configuration

Configured the IPsec transform set using AH for authentication and ESP for encryption.

```cisco
crypto ipsec transform-set set_1 ah-sha-hmac esp-des
```

![IPsec Transform Set](IMG_9989.jpeg)

## Step 6 - Crypto Map Configuration

Configured the crypto map to associate the remote VPN peer, transform set, and extended ACL.

```cisco
crypto map crypto_map 1 ipsec-isakmp
 set peer 10.2.2.2
 set transform-set set_1
 match address 110
 exit

interface FastEthernet0/0
 crypto map crypto_map
```

![Crypto Map Configuration](IMG_9990.jpeg)

## Step 7 - Remote VPN Peer Configuration

The remote VPN peer requires matching IKE and IPsec parameters, the same pre-shared key, and a mirrored extended ACL.

Expected P2R1 configuration:

```cisco
crypto isakmp policy 1
 encryption des
 hash md5
 authentication pre-share
 group 1
 exit

crypto isakmp key <LAB-KEY> address 10.2.2.1

access-list 110 permit ip 10.1.2.0 0.0.0.255 10.1.1.0 0.0.0.255

crypto ipsec transform-set set_1 ah-sha-hmac esp-des

crypto map crypto_map 1 ipsec-isakmp
 set peer 10.2.2.1
 set transform-set set_1
 match address 110
 exit

interface FastEthernet0/0
 crypto map crypto_map
```

Note: The complete P2R1 configuration is not visible in the captured screenshots. The commands above represent the expected matching peer configuration.

## Step 8 - IPsec Verification

The following Cisco IOS commands were used to verify IPsec configuration:

```cisco
show crypto ipsec sa
show crypto isakmp policy
show crypto ipsec transform-set
show crypto map
```

Additional troubleshooting commands:

```cisco
show crypto isakmp sa
show access-lists 110
show ip route
show ip interface brief
show ip protocols
```

![IPsec Verification](IMG_9991.jpeg)

## Step 9 - End-to-End Connectivity Testing

### Site 1 to Site 2

```cisco
P1R2# ping 10.1.2.2
```

Result: 100% successful (5/5).

![Site 1 Connectivity Verification](IMG_9992.jpeg)

### Site 2 to Site 1

```cisco
P2R2# ping 10.1.1.2
```

Result: 100% successful (5/5).

![Site 2 Connectivity Verification](IMG_9993.jpeg)

## Verification Results

| Verification | Result |
|--------------|--------|
| Site 1 to Site 2 Ping | 100% Successful |
| Site 2 to Site 1 Ping | 100% Successful |
| Packets Encapsulated | 10 |
| Packets Encrypted | 10 |
| Packets Decapsulated | 10 |
| Packets Decrypted | 10 |
| Send Errors | 0 |
| Receive Errors | 0 |

## Troubleshooting Methodology

- Verify physical and logical interface status.
- Verify IP addressing and subnet masks.
- Verify routing and remote peer reachability.
- Verify matching IKE Phase 1 parameters.
- Verify pre-shared key authentication.
- Verify mirrored crypto ACLs.
- Verify matching IPsec transform sets.
- Verify crypto map interface assignment.
- Verify encryption and decryption counters.
- Perform bidirectional connectivity testing.

## Technical Skills Demonstrated

- Cisco IOS Configuration
- IPsec Site-to-Site VPN
- IKE Phase 1 and Phase 2
- ISAKMP Configuration
- Pre-shared Key Authentication
- Extended Access Control Lists
- Crypto Map Configuration
- IPsec Transform Sets
- AH and ESP Protocols
- RIPv2 Dynamic Routing
- VPN Troubleshooting
- Security Association Verification

## Production Security Considerations

This lab uses legacy cryptographic algorithms for educational purposes.

Modern enterprise deployments should use IKEv2, AES-GCM or AES with SHA-2 integrity protection, stronger Diffie-Hellman groups, and Perfect Forward Secrecy.

DES, MD5, and Diffie-Hellman Group 1 are not recommended for production environments.

## Conclusion

This lab demonstrates the implementation and verification of a policy-based IPsec Site-to-Site VPN using Cisco IOS routers.

Bidirectional connectivity was successfully verified with a 100% ping success rate. IPsec counters reported successful encryption and decryption with zero send and receive errors.

## Lab Status

Completed - Connectivity and IPsec counters verified.

## Difficulty Level

Intermediate to Advanced - CCNP Enterprise
