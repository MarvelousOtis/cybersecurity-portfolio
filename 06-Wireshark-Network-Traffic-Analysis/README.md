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

## Tuesday: Practical Network Traffic Analysis

### 1. Project Overview

This exercise involved analysing captured network traffic using Wireshark to understand communication between network endpoints, identify protocols, and examine the flow of data.

The exercise focused on protocol distribution, UDP and TCP conversations, HTTP requests and responses, and interpreting network traffic patterns from a security analyst's perspective.

### 2. Objectives

- Examine the protocols present in a network capture.
- Analyse communication between network endpoints.
- Compare incoming and outgoing packet and data volumes.
- Inspect HTTP requests and server responses.
- Identify normal traffic patterns and understand when further investigation may be necessary.
  
### 3. Tools Used

- Wireshark
- Windows 10
- Wi-Fi network interface

### 4. Methodology

**4.1 Network Traffic Capture**

- Selected the Wi-Fi interface in Wireshark.
- Started a fresh packet capture.
- Browsed a few websites for approximately 60 seconds.
- Stopped the capture for analysis.

**4.2 Protocol Hierarchy Analysis**

- Used Statistics → Protocol Hierarchy to examine the protocols present in the capture.
- Identified UDP, TCP, QUIC IETF, and TLS among the observed protocols.
- Compared their relative presence in the captured traffic.

**4.3 UDP Conversation Analysis**

- Used Statistics → Conversations → UDP.
- Examined the conversation with the highest packet count.
- Recorded the ports, packet counts, and data transferred in both directions.
- Applied the `quic` display filter to inspect QUIC packets.

**4.4 TCP Conversation Analysis**

- Used Statistics → Conversations → TCP.
- Examined the conversation with the highest packet count.
- Recorded the endpoint ports, packet counts, and data transferred.
- Applied the `http` display filter to inspect HTTP communication.

**4.5 HTTP Request and Response Inspection**

- Identified an HTTP GET request.
- Examined the destination hostname.
- Inspected the server response and recorded its status code and content type.

### 5. Findings and Observations

**5.1 Protocol Hierarchy**

The following protocols were identified in the captured traffic, ranked from highest to lowest according to the displayed protocol hierarchy:

1. UDP
2. TCP
3. QUIC IETF
4. TLS

**5.2 UDP Conversation Analysis**

The highest-packet UDP conversation examined had the following characteristics:

| Measurement | Observation |
|---|---|
| Port A | 55361 |
| Port B | 443 |
| Packets A → B | 307 |
| Packets B → A | 2,198 |
| Bytes A → B | 37 KB |
| Bytes B → A | 3 MB |

The conversation showed substantially more incoming data than outgoing data. This can occur during normal web activity, where a client sends requests and receives larger responses.

**5.3 QUIC Packet Inspection**

A QUIC Initial packet was examined and the following details were observed:

| Field | Observation |
|---|---|
| QUIC Version | 1 |
| Packet Type | Initial (0) |
| CRYPTO Data Length | 1,137 bytes |
| Destination Connection ID | Present |
| Server Name | Not identified |

The inspection confirmed the presence of QUIC connection-establishment traffic. However, the server name could not be identified from the packet details examined.

**5.4 TCP Conversation Analysis**

The highest-packet TCP conversation examined had these characteristics:

| Measurement | Observation |
|---|---|
| Port A | 61535 |
| Port B | 80 |
| Packets A → B | 10 |
| Packets B → A | 10 |
| Bytes A → B | 1 KB |
| Bytes B → A | 9 KB |

**5.5 HTTP Request and Response**

An HTTP request was identified with the following details:

| Field | Observation |
|---|---|
| Request Method | GET |
| Host | 3.au.download.windowsupdate.com |
| Status Code | 200 OK |
| Content-Type | application/octet-stream |

The request received a successful HTTP response. The content type indicates that the response contained binary data rather than a typical HTML document. This is consistent with a download-related request.

### 6. Security Analysis

The captured traffic showed communication consistent with normal web browsing and update-related activity.

The UDP conversation transferred significantly more data from endpoint B to endpoint A than in the opposite direction. Similarly, the TCP conversation transferred more data from the endpoint using port 80 than from the endpoint using the temporary client port.

These patterns can occur during normal client-server communication because requests are often smaller than the responses returned by servers.

The HTTP request to `3.au.download.windowsupdate.com` returned a status code of 200 OK, with a content type of `application/octet-stream`. This was consistent with a successful download-related response.

No specific malicious activity was established from the conversations examined. However, the observations alone are not sufficient to establish that all captured traffic was safe.

### 7. Limitations

- The capture lasted approximately 60 seconds and represented only a small sample of network activity.
- Some application data was encrypted and could not be directly inspected.
- A server name could not be identified from the QUIC packet examined.
- The analysis was limited to selected conversations and packets rather than every packet in the capture.
- No conclusion about malicious activity could be made from traffic volume or port numbers alone.

### 8. Lessons Learned

Through this exercise, I learned how to:

- Use Wireshark's Protocol Hierarchy to examine network protocols.
- Analyse UDP and TCP conversations.
- Interpret packet counts and data transfer in both directions.
- Identify HTTP GET requests and inspect server responses.
- Examine QUIC Initial packets and connection metadata.
- Distinguish between unusual-looking traffic and evidence of suspicious activity.

### 9. Conclusion

This exercise provided practical experience in network traffic analysis using Wireshark. It improved my understanding of client-server communication, protocol behaviour, traffic direction, and the importance of examining network evidence before drawing security conclusions.
