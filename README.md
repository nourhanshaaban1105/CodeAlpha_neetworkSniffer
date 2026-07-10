# Network Sniffer - CodeAlpha Internship

## Description
A Python-based network sniffer that captures and analyzes network packets in real time.

## Tools & Libraries Used
- Python 3
- Scapy
- Npcap (for Windows)

## How to Run

### Requirements
- Python 3.x
- Npcap installed (https://npcap.com)

### Installation
pip install scapy

### Run (as Administrator)
python sniffer.py

## Output Example
[+] Packet Captured:
    Source IP      : 192.168.1.5
    Destination IP : 142.250.80.46
    Protocol       : TCP
    Src Port       : 443
    Dst Port       : 52341

## What I Learned
- How network packets are structured
- How data flows through a network
- Basics of TCP, UDP, and ICMP protocols
- How to use Scapy for packet capturing