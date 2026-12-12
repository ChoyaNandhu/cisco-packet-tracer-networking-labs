# PAT – Port Address Translation (NAT Overload)

## Overview

Port Address Translation (PAT) is a type of NAT that allows multiple devices in a private network to share a single public IP address.

PAT uses different port numbers to identify individual connections.

It is also known as NAT Overload.

## Why Do We Use PAT?

- To allow multiple private devices to access the internet.
- To conserve public IPv4 addresses.
- To share one public IP address among multiple internal devices.
- To distinguish connections using TCP and UDP port numbers.

## Topology

![PAT Topology](pat-topology.png)

## Lab File

`pat-lab.pkt`

Open this file using Cisco Packet Tracer to explore the configuration.

## Working Principle

1. Multiple internal devices send traffic to external networks.
2. The router identifies traffic arriving through its NAT inside interface.
3. The router translates private source IP addresses into a public IP address.
4. It uses different port numbers to distinguish individual connections.
5. The translated packets are forwarded to the external network.
6. Return traffic is matched using the translation table and forwarded to the correct internal device.

## Key Concepts

- Port Address Translation
- NAT Overload
- NAT Inside and NAT Outside Interfaces
- Inside Local Address
- Inside Global Address
- TCP and UDP Port Numbers
- Access Control List (ACL)

## Verification

Useful Cisco IOS commands:

```text
show ip nat translations
show ip nat statistics
show access-lists
show running-config
```

## Learning Outcomes

- Understand Port Address Translation.
- Configure PAT using NAT Overload.
- Allow multiple private devices to share one public IP.
- Understand how port numbers distinguish connections.
- Verify PAT translations.
- Understand the difference between Static NAT, Dynamic NAT, and PAT.
