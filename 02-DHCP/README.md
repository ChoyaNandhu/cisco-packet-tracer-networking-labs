# 02. DHCP – Dynamic Host Configuration Protocol

## Concepts Covered

- DHCP (Dynamic Host Configuration Protocol)
- DHCP Server and DHCP Client
- Automatic IP Address Assignment
- IP Address and Subnet Mask
- Default Gateway Assignment
- DNS Server Assignment
- DHCP DORA Process
- Router DHCP Configuration
- Network Connectivity

## Why Do We Use DHCP?

DHCP is used to automatically assign network configuration to devices.

Without DHCP, a network administrator must manually configure the IP address, subnet mask, default gateway and DNS server on every device.

With DHCP, a DHCP server automatically provides these settings to clients, reducing manual configuration and IP address conflicts.

## DHCP DORA Process

1. **Discover:** Client broadcasts a request to find a DHCP server.
2. **Offer:** DHCP server offers an available IP address and network settings.
3. **Request:** Client requests the offered IP address.
4. **Acknowledgement (ACK):** Server confirms the lease and configuration.

## Lab Files

- `DHCP Lab 1 router .pkt` – Cisco Packet Tracer DHCP lab.
- `dhcp-topology.png` – DHCP network topology screenshot.

## Practical Objective

Configure a router as a DHCP server and verify that client devices automatically receive their network configuration.
