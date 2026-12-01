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

Command:
```bash
ping -c 5 8.8.8.8
```

Observations:
- Captured ICMP Echo Request and Echo Reply packets.
- Identified the source IP address as `10.0.2.15`.
- Identified the destination IP address
