# RIP – Routing Information Protocol

## Overview

Routing Information Protocol (RIP) is a dynamic distance-vector routing protocol used by routers to exchange routing information and learn remote networks automatically.

RIP uses hop count as its routing metric. The maximum usable hop count is 15. A metric of 16 represents an unreachable network.

## Why Do We Use RIP?

- To exchange routing information between routers automatically.
- To discover remote networks.
- To reduce the need for manually configured routes.
- To update routing tables when network routes change.

## Topology

![RIP Topology](rip-topology.png)

## Lab File

`rip-lab.pkt`

Open this file using Cisco Packet Tracer.

## Verified Router Configuration

### Interface Addressing

| Interface | IP Address | Status |
|---|---|---|
| FastEthernet0/0 | 192.168.1.1 | Up/Up |
| FastEthernet0/1 | 192.168.3.4 | Up/Up |

### Configured Networks

- 192.168.1.0/24
- 192.168.3.0/24

### Learned Remote Route

The router learned this remote network through RIP:

`192.168.2.0/24`

Next-hop address: `192.168.3.3`

RIP metric: 1 hop

Administrative Distance: 120

## Working Principle

1. Routers enable RIP and identify their participating networks.
2. RIP routers exchange routing updates with neighboring routers.
3. Each router learns available remote networks.
4. RIP calculates the route metric using hop count.
5. The router selects the best available route and adds it to the routing table.
6. Routers periodically exchange updates to maintain routing information.

## RIP Characteristics

- Distance-vector routing protocol.
- Uses hop count as its metric.
- Sends periodic updates every 30 seconds.
- Maximum usable hop count: 15.
- Administrative Distance: 120.
- Supports RIPv1 and RIPv2.

## Verification Commands

```text
show ip protocols
show ip route
show ip interface brief
show running-config
```

## Learning Outcomes

- Understand dynamic routing.
- Understand RIP and distance-vector routing.
- Identify RIPv1 configuration.
- Understand hop-count metrics.
- Read RIP-learned routes in a routing table.
- Verify neighboring router and interface information.
