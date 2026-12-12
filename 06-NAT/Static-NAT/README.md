# Static NAT

## Overview

Static Network Address Translation (Static NAT) provides a fixed one-to-one mapping between a private IP address and a public IP address.

The mapping remains the same until the administrator changes the configuration.

## Why Do We Use Static NAT?

- To make an internal server reachable using a consistent public IP address.
- To provide fixed address translation.
- To allow external networks to communicate with specific internal devices.

## Topology

![Static NAT Topology](static-nat-topology.png)

## Lab File

`static-nat.pkt`

Open this file using Cisco Packet Tracer to explore the configuration.

## Working Principle

1. An internal device sends traffic towards an external network.
2. The router checks its Static NAT translation.
3. The private inside-local IP address is translated to its configured public inside-global IP address.
4. The translated packet is forwarded towards the external network.
5. Return traffic is translated back to the original private IP address.

## Key Concepts

- Inside Local Address
- Inside Global Address
- Outside Local Address
- Outside Global Address
- One-to-One IP Address Mapping
- NAT Inside and NAT Outside Interfaces

## Verification

Useful Cisco IOS commands:

```text
show ip nat translations
show ip nat statistics
show running-config
```

Use these commands to inspect NAT translations and configuration.

## Learning Outcomes

- Understand one-to-one NAT mapping.
- Configure Static NAT on a router.
- Identify inside-local and inside-global addresses.
- Verify NAT translations.
- Understand how private IP addresses are represented externally.
