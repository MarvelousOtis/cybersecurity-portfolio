# Wireshark Network Traffic Analysis

## 1. Project Overview

This project involved capturing and analysing network traffic using Wireshark. The exercise focused on understanding how devices communicate over a network and identifying common network protocols.

The practical exercise covered DNS queries and responses, TCP connection establishment, HTTP requests and responses, and HTTPS traffic using TLS.

## 2. Tools Used

- Wireshark
- Windows 10
- Web browser

## 3. Objectives

- Capture and inspect live network traffic.
- Identify common protocols such as TCP, UDP, DNS and TLS.
- Understand how DNS resolves domain names.
- Examine the TCP three-way handshake.
- Analyse HTTP requests and server responses.
- Understand how TLS supports secure HTTPS communication.

## 4. Practical Activities

### A. Protocol Identification

Captured network traffic and identified TCP, UDP and QUIC packets.

### B. DNS Analysis

Applied the DNS display filter and examined DNS queries and responses.

Observed the domain `signaler-pa.clients6.google.com` and identified an A record in the DNS response.

An A record maps a domain name to an IPv4 address.

### C. TCP Three-Way Handshake

Identified and examined the three stages of TCP connection establishment:

1. SYN: The client initiates a connection.
2. SYN-ACK: The server acknowledges the request and responds.
3. ACK: The client acknowledges the response.

This process establishes a TCP connection before data exchange.

### D. HTTP Analysis

Visited `http://example.com` and inspected the HTTP traffic.

Observed:

- Request Method: GET
- Request URI: /
- Host: example.com
- Response Status: HTTP/1.1 200 OK
- Content-Type: text/html

The GET request asked the server to return the website's homepage. The 200 OK response indicated that the request was successful.

### E. HTTPS and TLS Analysis

Applied the TLS display filter and examined a Client Hello packet.

Identified the Server Name Indication (SNI), which allows a client to indicate the hostname it wants to connect to during the TLS handshake.

Also learned that HTTPS uses TLS to provide encryption, data integrity and authentication.

## 5. Key Findings and Lessons Learned

- DNS translates domain names into IP addresses.
- DNS queries and responses travel in opposite directions.
- TCP uses a three-way handshake to establish connections.
- HTTP requests allow browsers to request resources from web servers.
- HTTP status codes communicate the outcome of requests.
- HTTPS uses TLS to protect data exchanged between clients and servers.
- Wireshark allows network analysts to inspect communication and understand network behaviour.

## 6. Conclusion

This exercise provided practical experience using Wireshark to capture and analyse network traffic. It improved my understanding of common network protocols, DNS resolution, TCP connection establishment and secure web communication.

## 7. Screenshots

Screenshots documenting the practical activities are available in the `Screenshots` folder.

- `01-dns-analysis.png`
- `02-tcp-three-way-handshake.png`
- `03-http-request-response.png`
- `04-tls-client-hello.png`
