# 07. Firewall

## Overview

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts as a barrier between trusted and untrusted networks.

## Why Do We Use a Firewall?

- To protect internal networks from unauthorized access.
- To allow or block network traffic based on security policies.
- To control communication between different networks.
- To restrict unwanted traffic.
- To improve network security.

## Concepts Covered

- Firewall Fundamentals
- Packet Filtering
- Access Control Lists (ACL)
- Standard ACL
- Extended ACL
- Permit and Deny Rules
- Inbound and Outbound Traffic Filtering
- Network Security Policies

## Topology

![Firewall Topology](firewall-topology.png)

## Lab File

`firewall.pkt`

Open this file using Cisco Packet Tracer to explore the network configuration.

## Working Principle

1. A device sends a packet through the network.
2. The firewall evaluates the packet against configured security rules.
3. It checks relevant information such as source IP, destination IP, and protocol.
4. If the traffic matches a permit rule, it is allowed.
5. If the traffic matches a deny rule, it is blocked.
6. The resulting traffic decision enforces the network security policy.

## Key Concepts

### Standard ACL
Filters traffic primarily based on the source IP address.

### Extended ACL
Can filter traffic based on:
- Source IP address
- Destination IP address
- Protocol (TCP, UDP, ICMP)
- Port numbers

### Inbound Filtering
Controls packets entering an interface.

### Outbound Filtering
Controls packets leaving an interface.

## Verification

Useful Cisco IOS commands:

```text
show access-lists
show ip interface
show running-config
show ip route
```

## Learning Outcomes

- Understand firewall fundamentals.
- Understand packet filtering.
- Configure ACL-based traffic control.
- Differentiate Standard and Extended ACLs.
- Understand inbound and outbound filtering.
- Verify permitted and denied traffic.

