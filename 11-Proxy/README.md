# Lab 11 – Proxy Server

## Objective
To understand the purpose of a proxy server and how it works between clients and destination servers.

## Why Do We Use a Proxy Server?

A proxy server acts as an intermediary between a client and the internet.

Main purposes:

- Privacy – Hides the client's IP address from destination servers in typical forward-proxy setups.
- Access Control – Controls which websites users can access.
- Content Filtering – Blocks unwanted or malicious websites.
- Caching – Stores frequently accessed content to reduce repeated downloads.
- Monitoring – Records users' web-access activity.
- Security – Helps inspect and control network traffic.

## Network Devices
- Cisco Routers
- Cisco 2960 Switches
- Client PCs
- Proxy Server
- DNS Server
- Web Server

## Network Architecture
1. Home Network
2. ISP Network
3. Server Network

## Key Concepts
- Forward Proxy
- Client-server communication
- DNS resolution
- Network routing
- ICMP connectivity testing

## Testing
ICMP connectivity tested between PC2 and PC4.

## Packet Tracer Limitation
Cisco Packet Tracer does not implement a complete HTTP forward-proxy service. This lab demonstrates proxy architecture and supported connectivity.

## Files Included
All three files are inside the 11-Proxy folder:

1. proxy.pkt – Packet Tracer project.
2. proxy-topology.png – Network topology image.
3. README.md – Lab documentation.

## Tool
Cisco Packet Tracer
