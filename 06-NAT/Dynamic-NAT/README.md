# Dynamic NAT

## Overview

Dynamic Network Address Translation (Dynamic NAT) automatically maps private IP addresses to public IP addresses selected from a configured pool.

Unlike Static NAT, the mapping is not permanently fixed. The router selects an available public IP address when a translation is needed.

## Why Do We Use Dynamic NAT?

- To allow internal devices to communicate with external networks.
- To use a pool of available public IP addresses.
- To translate private addresses dynamically.
- To manage public IP address allocation through a router.

## Topology

![Dynamic NAT Topology](dynamic-nat-topology.png)

## Lab File

`dynamic-nat.pkt`

Open this file using Cisco Packet Tracer to explore the configuration.

## Working Principle

1. An internal device sends traffic to an external network.
2. The router identifies the traffic from its NAT inside interface.
3. The router checks the configured NAT pool.
4. An available public IP address is assigned to the internal device's translation.
5. The router forwards the translated packet to the external network.
6. Return traffic is translated back to the original private IP address.

## Key Concepts

- NAT Pool
- Access Control List (ACL)
- Inside Local Address
- Inside Global Address
- NAT Inside and NAT Outside Interfaces
- Dynamic Address Mapping

## Verification

Useful Cisco IOS commands:

```text
show ip nat translations
show ip nat statistics
show access-lists
show running-config
```

## Learning Outcomes

- Understand Dynamic NAT.
- Configure a public IP address pool.
- Use an ACL to identify traffic eligible for NAT.
- Configure dynamic address translation.
- Verify NAT translations and statistics.
- Understand the difference between Static NAT and Dynamic NAT.

