# FTP – File Transfer Protocol

## Overview

FTP (File Transfer Protocol) is an application-layer protocol used to transfer files between a client and a server over a TCP/IP network.

FTP allows users to upload and download files from a remote FTP server.

## Why Do We Use FTP?

- To transfer files between computers.
- To upload files to a server.
- To download files from a remote server.
- To manage files stored on a remote system.

## Topology

![FTP Network Topology](ftp-topology.png)

## Lab File

`ftp-lab.pkt`

Open this file using Cisco Packet Tracer.

## Components Used

- FTP Server
- Client PC
- Network devices and connections

## Working Principle

1. The FTP server is configured with an IP address.
2. FTP service is enabled on the server.
3. FTP users and permissions are configured.
4. The client communicates with the FTP server over the network.
5. The client authenticates using an FTP username and password.
6. The client can upload or download permitted files.

## FTP Ports

| Port | Purpose |
|---|---|
| TCP 21 | FTP control connection |
| TCP 20 | Traditional active-mode FTP data connection |

In passive FTP mode, the server uses a negotiated data port instead of the traditional active-mode data connection.

## Verification Commands

```text
ipconfig
ping <FTP-Server-IP>
ftp <FTP-Server-IP>
dir
get filename
put filename
quit
```

## Security Note

Traditional FTP does not encrypt usernames, passwords, or transferred files. SFTP and FTPS provide more secure alternatives.

## Learning Outcomes

- Understand FTP and file transfer.
- Understand client-server communication.
- Configure an FTP service.
- Understand FTP control and data connections.
- Test FTP connectivity and file transfers.
