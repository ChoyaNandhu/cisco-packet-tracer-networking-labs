# 10. SMTP – Simple Mail Transfer Protocol

## Overview

SMTP (Simple Mail Transfer Protocol) is an application-layer protocol used to send emails from clients to mail servers and transfer emails between mail servers.

## Why Do We Use SMTP?

- To send outgoing emails.
- To transfer emails between mail servers.
- To enable email communication over networks.

## Topology

![SMTP Network Topology](smtp-topology.png)

## Lab File

`smtp-lab.pkt`

## Working Principle

1. Configure IP addressing on the email server and client devices.
2. Enable SMTP service on the email server.
3. Configure the email domain and user accounts.
4. Configure email settings on client devices.
5. The sender's email client uses SMTP to send a message.
6. The recipient retrieves the message using POP3 or IMAP.

## Common Email Protocol Ports

| Protocol | Port | Purpose |
|---|---:|---|
| SMTP | TCP 25 | Mail server-to-server transfer |
| SMTP Submission | TCP 587 | Client email submission |
| SMTP over TLS | TCP 465 | Secure email submission |
| POP3 | TCP 110 | Email retrieval |
| POP3 over TLS | TCP 995 | Secure email retrieval |

## Verification

- Test connectivity using `ping <Email-Server-IP>`.
- Send a test email from one client.
- Check whether the recipient receives the email.

## Key Concepts Learned

- SMTP and its purpose.
- Email server configuration.
- Email client configuration.
- Email transmission and retrieval.
- Difference between SMTP and POP3.

## Learning Outcome

Understand how email communication works in a network and how SMTP is used to send emails.
