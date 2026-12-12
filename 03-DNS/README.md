# 03. DNS – Domain Name System

## Concepts Covered

- Domain Name System (DNS)
- DNS Client and DNS Server
- Domain Names and IP Addresses
- DNS Query and Response
- DNS A Records
- Name Resolution
- DNS Server Configuration
- Client-Server Communication

## Why Do We Use DNS?

Computers communicate with each other using IP addresses. However, remembering IP addresses for every website is difficult.

DNS solves this problem by translating human-readable domain names into IP addresses.

**Example:**

- Domain name: `www.example.com`
- DNS server: Resolves the domain name.
- Result: The IP address associated with that domain.

When a client wants to access a website, it sends a DNS query to a DNS server. The server responds with the corresponding IP address if it has the requested record.

## Basic DNS Resolution Process

1. The client requests a domain name.
2. The DNS resolver receives the query.
3. The resolver looks up the DNS record.
4. The DNS server returns the IP address.
5. The client uses the IP address to communicate with the destination.

## Lab Files

- `Dns lab switch.pkt` – Cisco Packet Tracer DNS simulation.
- `dns-topology.png` – DNS network topology screenshot.

## Practical Objective

Configure a DNS server in Cisco Packet Tracer and verify that client devices can resolve domain names into IP addresses.
