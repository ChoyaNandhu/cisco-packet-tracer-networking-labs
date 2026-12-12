# 04. VLAN – Virtual Local Area Network

## Concepts Covered

- Virtual Local Area Network (VLAN)
- VLAN Creation and Configuration
- VLAN IDs
- VLAN Membership
- Access Ports
- Broadcast Domain Separation
- Switch Port Assignment
- VLAN Verification
- Inter-VLAN Communication

## Why Do We Use VLANs?

A VLAN logically divides a physical switch into multiple separate Layer 2 broadcast domains.

VLANs help organizations separate departments, improve network management, reduce unnecessary broadcast traffic, and provide logical network segmentation.

## Network Topology

![VLAN Network Topology](vlan-topology.png)

## VLAN Configuration

This lab uses one Cisco switch and six PCs divided into two VLANs.

| VLAN ID | VLAN Name | Switch Ports | Devices |
|---|---|---|---|
| 10 | Purchase | Fa0/1 – Fa0/3 | 3 PCs |
| 11 | Sales | Fa0/4 – Fa0/6 | 3 PCs |

## Practical Configuration

The following Cisco IOS commands create the VLANs and assign switch ports.

### Create VLAN 10

```text
enable
configure terminal
vlan 10
name purchase
exit
```

### Create VLAN 11

```text
vlan 11
name sales
exit
```

### Assign Ports to VLAN 10

```text
interface range fa0/1-3
switchport mode access
switchport access vlan 10
exit
```

### Assign Ports to VLAN 11

```text
interface range fa0/4-6
switchport mode access
switchport access vlan 11
exit
```

### Verify VLAN Configuration

```text
show vlan brief
```

## Expected Result

- Three Purchase PCs belong to VLAN 10.
- Three Sales PCs belong to VLAN 11.
- Each VLAN has its own Layer 2 broadcast domain.
- Broadcast traffic is separated between VLANs.

Communication between different VLANs requires Layer 3 routing.

## Lab Objective

To understand VLAN creation, switch port assignment, logical network segmentation, and broadcast domain separation using Cisco Packet Tracer.

## Lab File

`VLAN.pkt` – Cisco Packet Tracer practical lab.
