# 06. Network Address Translation (NAT)

## Overview

Network Address Translation (NAT) is a networking technique used by routers to translate IP addresses between private and public networks.

NAT allows devices in a private network to communicate with external networks using public IP addresses.

## Why Do We Use NAT?

- To allow private network devices to access the internet.
- To conserve public IPv4 addresses.
- To hide internal private IP addressing from external networks.
- To enable communication between private and public networks.

## NAT Types Covered

### 1. Static NAT
- One-to-one mapping between a private IP address and a public IP address.
- Provides a fixed address translation.
- Commonly used when an internal server needs a consistent public IP.

### 2. Dynamic NAT
- Maps private IP addresses to public IP addresses from a configured pool.
- Uses available public IP addresses dynamically.
- Requires a pool of public IP addresses.

### 3. PAT (Port Address Translation)
- Allows multiple private devices to share one public IP address.
- Uses port numbers to distinguish connections.
- Also called NAT Overload.

## NAT Comparison

| NAT Type | Translation | Public IP Usage |
|---|---|---|
| Static NAT | One-to-one | One per internal device |
| Dynamic NAT | Private-to-public pool | Uses available pool addresses |
| PAT | Many-to-one | Shared public IP |

## Lab Structure

- `Static-NAT/` – Static NAT configuration and topology.
- `Dynamic-NAT/` – Dynamic NAT configuration and topology.
- `PAT/` – PAT configuration and topology.

## Tools Used

- Cisco Packet Tracer
- Routers
- Switches
- PCs / End Devices

## Learning Outcomes

- Understand why NAT is required.
- Configure Static NAT.
- Configure Dynamic NAT using a public IP pool.
- Configure PAT using NAT Overload.
- Understand inside and outside NAT interfaces.
- Verify address translation and connectivity.

## Lab Files

Each NAT type contains its own Packet Tracer project, topology image, and documentation.
