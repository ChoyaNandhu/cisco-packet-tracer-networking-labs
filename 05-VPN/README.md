# 05. Site-to-Site IPsec VPN

## Overview

This lab demonstrates how to configure a Site-to-Site IPsec VPN using Cisco Packet Tracer.

A Site-to-Site VPN establishes a secure communication tunnel between two geographically separated private networks over an untrusted network such as the Internet.

## Concepts Covered

- Virtual Private Network (VPN)
- Site-to-Site VPN
- IPsec VPN
- VPN Tunnel
- Encryption and Decryption
- Authentication
- Internet-based secure communication
- VPN Configuration and Verification

## Why Do We Use a Site-to-Site VPN?

Organizations often have multiple branch offices that need to communicate securely.

A Site-to-Site VPN allows two private networks to exchange data securely over a public network without requiring a dedicated private connection.

## Network Topology

![Site-to-Site VPN Topology](vpn-topology.png)

## Lab File

- `VPN LAB .pkt` – Cisco Packet Tracer project file.
- `vpn-topology.png` – Site-to-Site VPN network topology.

## Working Principle

1. A device in Office A sends traffic to a device in Office B.
2. The source router identifies traffic that should pass through the VPN tunnel.
3. IPsec protects the traffic through encryption and authentication.
4. The protected traffic travels across the public network.
5. The destination router verifies and decrypts the traffic.
6. The original packet is forwarded to the destination network.

## Technologies Used

- Cisco Packet Tracer
- Cisco Routers
- IPsec VPN
- Internet/WAN Network

## Verification

VPN connectivity and communication should be verified using the available Packet Tracer testing tools and router commands.

## Learning Outcome

Understood the purpose, architecture and working principle of a Site-to-Site IPsec VPN and how it provides secure communication between geographically separated networks.
