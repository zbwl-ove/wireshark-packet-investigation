# Wireshark Network Traffic Investigation

A hands-on network analysis project focused on capturing, inspecting, and understanding network traffic using Wireshark.

This project covers three fundamental network protocols: DNS, HTTP, and TCP. Each investigation includes packet captures, practical analysis, and supporting evidence.

## Project Objectives

- Capture live network traffic using Wireshark.
- Understand how DNS queries and responses work.
- Inspect HTTP requests and server responses.
- Investigate TCP connection establishment.
- Identify important packet fields and protocol behavior.
- Document findings using packet captures and screenshots.

## Environment & Tools

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Packet Analyzer | Wireshark |
| Network Interface | wlan0 |
| DNS Utility | nslookup |
| Network Utility | curl |

---

## 1. DNS Traffic Analysis

### Objective

Capture and analyze DNS queries and responses to understand how domain name resolution works.

### Methodology

1. Generated DNS traffic using `nslookup`.
2. Captured packets using Wireshark.
3. Applied the `dns` display filter.
4. Identified DNS queries and corresponding responses.
5. Inspected DNS record types and answer records.

### Investigation Details

- Target Domain: `tryhackme.com`
- DNS Server: `10.210.154.24`
- Client IP: `10.210.154.211`
- Query Types: A and AAAA
- AAAA Response: 2 answer records
- Observed Response Time: 53.625232 ms

### Key Findings

- Identified DNS query and response communication.
- Observed A and AAAA record requests.
- Identified source and destination IP addresses.
- Examined DNS response records and response timing.

### Evidence

- [View DNS Query and Response Screenshot](screenshots/dns/dns-query-response.png)
- [View DNS Packet Capture](captures/dns-capture.pcapng)

---

## 2. HTTP Traffic Analysis

### Objective

Capture and inspect HTTP communication between a client and a web server.

### Methodology

1. Generated HTTP traffic by visiting `http://httpforever.com`.
2. Captured network packets using Wireshark.
3. Applied the `http` display filter.
4. Identified HTTP GET requests and server responses.
5. Inspected HTTP request URIs, response status codes, and content types.

### Investigation Details

- Target Domain: `httpforever.com`
- Protocol: HTTP/1.1
- Request Method: GET
- Observed Response: `200 OK`
- Requested Resource: `/js/theme.js`
- Content Type: `application/javascript`

### Key Findings

- Identified HTTP GET requests.
- Observed successful HTTP responses.
- Inspected requested resources and response headers.
- Examined HTTP communication in packet captures.

### Evidence

- [View HTTP Traffic Analysis Screenshot](screenshots/http/http-traffic.png)
- [View HTTP Packet Capture](captures/http-capture.pcapng)

---

## 3. TCP Traffic Analysis

### Objective

Capture and investigate TCP connection establishment and understand the TCP Three-Way Handshake.

### Methodology

1. Generated TCP traffic using `curl`.
2. Captured packets using Wireshark.
3. Applied TCP display filters.
4. Investigated TCP connection establishment.
5. Examined the SYN, SYN-ACK, and ACK handshake process.

### Key Concepts Investigated

| TCP Flag | Purpose |
|---|---|
| SYN | Initiates a TCP connection. |
| SYN-ACK | Acknowledges the connection request and responds. |
| ACK | Acknowledges the server's response. |

### Key Findings

- Investigated TCP connection establishment.
- Studied the Three-Way Handshake.
- Identified the purpose of TCP control flags.
- Practiced filtering and inspecting TCP packets.

### Evidence

- [View TCP Handshake Screenshot](screenshots/tcp/tcp-handshake.png)
- [View TCP Packet Capture](captures/tcp-capture.pcapng)

---

## Skills & Learning Outcomes

Through these practical investigations, I gained experience in:

- Network traffic capture and analysis.
- DNS query and response inspection.
- HTTP request and response analysis.
- TCP connection establishment.
- Identifying source and destination IP addresses.
- Using Wireshark display filters.
- Inspecting packet details and protocol fields.
- Documenting network investigation findings.

## Project Structure

```text
wireshark-packet-investigation/
├── captures/
│   ├── dns-capture.pcapng
│   ├── http-capture.pcapng
│   └── tcp-capture.pcapng
│
├── screenshots/
│   ├── dns/
│   │   └── dns-query-response.png
│   ├── http/
│   │   └── http-traffic.png
│   └── tcp/
│       └── tcp-handshake.png
│
└── README.md
```

## Disclaimer

This project was conducted for educational purposes using network traffic generated during personal lab exercises.

Packet captures may contain network metadata. Sensitive information should be reviewed and sanitized before public sharing.

---

**Project Status:** DNS, HTTP, and TCP investigations completed.
Packet captures may contain network metadata. Sensitive information should be reviewed and sanitized before public sharing.

---

**Project Status:** DNS, HTTP, and TCP investigations completed.
