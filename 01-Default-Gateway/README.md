## 01. Default Gateway

### Concepts Covered

- Default Gateway
- IP Addressing
- Subnet Mask
- Router and Switch Communication
- End-to-End Connectivity
- Packet Flow

### Why Do We Use a Default Gateway?

A default gateway is used to communicate with devices that belong to different networks.

When a computer wants to communicate with another device, it first checks whether the destination IP address belongs to its own network.

- **Same network:** The computer communicates directly with the destination device.
- **Different network:** The computer sends the packet to its default gateway (usually the router), which forwards it towards the destination network.

**Example:**

- PC1 IP address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`
- Destination IP: `192.168.2.10`

PC1 identifies that `192.168.2.10` belongs to a different network. Therefore, it sends the packet to its default gateway, `192.168.1.1`.

The router checks its routing table and forwards the packet towards the destination network.

**Without a valid default gateway, a computer generally cannot communicate with devices on other networks unless another route is configured.**

### Lab Files

- `default gateway lab.pkt` – Cisco Packet Tracer simulation.
- `default-gateway-topology.png` – Network topology screenshot.
