# Wireshark Network Traffic Analysis

## Project Overview
This project focuses on capturing and analysing network traffic using Wireshark in a Kali Linux virtual machine. The aim was to understand how different network protocols communicate and how packet analysis can help identify network activity.

## Objectives
- Capture and analyse ICMP traffic.
- Understand DNS queries and responses.
- Examine TCP communication and the three-way handshake.
- Identify source and destination IP addresses and port numbers.
- Understand basic network protocols through packet inspection.

## Tools and Environment
- **Operating System:** Kali Linux
- **Virtualisation:** Oracle VirtualBox
- **Network Analysis Tool:** Wireshark 4.6.6
- **Network Interface:** eth0
- **Network Mode:** NAT

## Practical Activities

### 1. ICMP Traffic Analysis

Generated ICMP traffic using the ping command.

**Command:**
```bash
ping -c 5 8.8.8.8
```

**Observations:**
- Captured ICMP Echo Request and Echo Reply packets.
- Identified the source IP address as `10.0.2.15`.
- Identified the destination IP address as `8.8.8.8`.
- Observed communication between the Kali machine and the destination.

### 2. DNS Traffic Analysis

Generated DNS traffic using:

```bash
nslookup google.com
```

**Observations:**
- Captured DNS Standard Query and Standard Query Response packets.
- Identified the queried domain as `google.com`.
- Observed A records, which provide IPv4 addresses.
- Observed AAAA records, which provide IPv6 addresses.

### 3. TCP Traffic Analysis

Generated TCP traffic using:

```bash
curl -I https://example.com
```

**Observations:**
- Identified TCP source and destination ports.
- Observed HTTPS communication over port `443`.
- Analysed the TCP three-way handshake:
  1. SYN
  2. SYN-ACK
  3. ACK
- Learned how a TCP connection is established.

## Project Files

- `icmp-traffic.pcapng` – ICMP packet capture.
- `dns-traffic.pcapng` – DNS packet capture.
- `tcp-handshake.pcapng` – TCP packet capture.
- PNG screenshots – Evidence of packet analysis and observations.

## Key Learning Outcomes

- Improved understanding of network communication.
- Learned how to capture and inspect packets using Wireshark.
- Understood the basic functions of ICMP, DNS and TCP.
- Learned to identify IP addresses, port numbers and TCP flags.
- Developed practical network traffic analysis skills.

## Conclusion

This project provided practical experience in network traffic analysis using Wireshark. It helped me understand how different protocols communicate and how packet
