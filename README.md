# HOW-TO-READ-TCPDUMP
TCPDUMP BASICS

# TCPdump Packet Analysis

## Overview

This document covers the fundamentals of interpreting TCPdump output, identifying TCP flags, understanding the TCP three-way handshake, and recognizing common network ports.

## 1. Reading TCPdump Output

Example packet:

```text
13:20:14.123456 IP 192.168.1.10.51544 > 142.250.72.14.443: Flags [S], seq 123456, win 64240, length 0
```

TCPdump output can be interpreted from left to right.

| Field | Description |
|---|---|
| 13:20:14.123456 | Packet timestamp |
| IP | IPv4 packet |
| 192.168.1.10 | Source IP address |
| 51544 | Source port |
| > | Direction of transmission |
| 142.250.72.14 | Destination IP address |
| 443 | Destination port |
| Flags [S] | TCP SYN flag |
| seq 123456 | TCP sequence number |
| win 64240 | Advertised TCP receive window |
| length 0 | No TCP payload |

### Packet Interpretation

The client at 192.168.1.10 is attempting to establish a TCP connection with 142.250.72.14 on destination port 443.

The SYN flag indicates a connection initiation attempt.

Port 443 is commonly associated with HTTPS.

## 2. TCP Flags

| Flag | Name | Function |
|---|---|---|
| [S] | SYN | Initiates a connection |
| [S.] | SYN + ACK | Acknowledges SYN and synchronizes sequence numbers |
| [.] | ACK | Acknowledges received information |
| [P.] | PSH + ACK | Requests prompt delivery of received data |
| [F.] | FIN + ACK | Initiates graceful connection termination |
| [R] | RST | Resets a connection |

### RST Flag

The RST flag is particularly useful during network troubleshooting.

Possible reasons for a TCP reset include:

- Connection refused
- Closed destination port
- Unexpected connection state
- Application termination
- Firewall or security policy behavior

A TCP reset alone does not establish the root cause.

## 3. TCP Three-Way Handshake

The TCP three-way handshake establishes a connection between a client and a server.

```text
CLIENT                         SERVER
   |                              |
   |---------- SYN [S] ---------->|
   |                              |
   |<------- SYN-ACK [S.] --------|
   |                              |
   |---------- ACK [.] ---------->|
   |                              |
   |     CONNECTION ESTABLISHED   |
```

### Stage 1: SYN

The client initiates a connection request.

### Stage 2: SYN-ACK

The server acknowledges the client's request and sends its own synchronization information.

### Stage 3: ACK

The client acknowledges the server's response.

The TCP connection is established.

## 4. Common Network Ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Secure remote access |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web communication |
| 443 | HTTPS | Encrypted web communication |
| 445 | SMB | Network file sharing |
| 3389 | RDP | Remote desktop access |

Port numbers indicate commonly associated services but do not guarantee which application is actually running.

## 5. Cybersecurity Applications

Understanding TCPdump output is useful for:

- Network traffic analysis
- Connectivity troubleshooting
- Security monitoring
- Incident response
- Authorized penetration testing
- Digital forensics
- Protocol analysis

## 6. Learning Objectives

- Identify source and destination IP addresses.
- Identify source and destination ports.
- Interpret TCP flags.
- Understand TCP connection establishment.
- Recognize common network protocols.
- Interpret basic packet capture information.

## Conclusion

TCPdump provides visibility into network communication at the packet level.

Understanding its output establishes a foundation for network troubleshooting, cybersecurity analysis, and authorized penetration testing.

---

Author: Karmy

Category: Cybersecurity / Networking

Status: Ongoing Learning Documentation
