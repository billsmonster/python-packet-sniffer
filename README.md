# Wireshark-Lite Packet Sniffer

A Python-based packet sniffer built with **Scapy** that captures and analyzes live network traffic from a chosen interface. This project is designed as a portfolio piece to demonstrate networking fundamentals, protocol analysis, packet inspection, traffic summarization, and basic security-oriented heuristics.

## Features

- Live packet capture
- Protocol parsing for:
  - ARP
  - IPv4
  - IPv6
  - TCP
  - UDP
  - ICMP
  - DNS
- BPF filter support
- Python-side filters for:
  - protocol
  - host
  - port
- Colorized terminal output
- Verbose payload preview
- Export support:
  - PCAP
  - CSV
  - JSONL
- Capture analytics:
  - top source IPs
  - top destination IPs
  - top destination ports
  - top services
  - top conversations
- Basic alerting heuristics:
  - high SYN count
  - high RST count
  - high DNS query volume
  - possible port-scan behavior
- Interface listing
- Windows-friendly privilege handling

## Why I Built This

I built this project to strengthen and demonstrate practical skills in:

- TCP/IP fundamentals
- protocol analysis
- packet inspection
- networking troubleshooting
- traffic visibility
- basic threat hunting logic
- Python scripting for security and networking

Rather than relying only on GUI tools, this project shows how packet analysis works under the hood.

## Technologies Used

- **Python 3**
- **Scapy**
- Standard library modules:
  - `argparse`
  - `csv`
  - `json`
  - `collections`
  - `datetime`
  - `os`
  - `re`

## How It Works

The program listens on a selected network interface and inspects packets in real time.  
Each packet is parsed into a normalized structure so the script can:

- identify the protocol
- extract source/destination addresses
- extract ports and TCP flags
- label common services by port
- preview packet payloads
- count traffic by protocol and host
- detect simple suspicious patterns
- export results for later analysis

## Supported Protocols

### ARP
Shows ARP requests and replies with IP and MAC information.

### IPv4 / IPv6
Extracts basic layer 3 details such as source IP, destination IP, and TTL/hop limit.

### TCP
Parses:
- source/destination ports
- TCP flags
- payload length
- likely service name

### UDP
Parses:
- source/destination ports
- payload length
- likely service name

### DNS
Detects DNS traffic and attempts to extract the queried domain name.

### ICMP / ICMPv6
Shows ICMP type/code information for packet inspection and troubleshooting.

## Basic Detection Logic

This tool includes simple heuristics to flag potentially interesting behavior:

- **High SYN count from one source**  
  May suggest repeated connection attempts or scan-like behavior.

- **High RST count from one source**  
  May indicate failed connections or noisy probing.

- **High DNS query volume from one source**  
  Could indicate automated activity or unusually chatty behavior.

- **Many unique destination ports from one source**  
  Can suggest port scanning.

These are not enterprise IDS signatures, but they demonstrate basic detection thinking.


git clone https://github.com/yourusername/wireshark-lite-packet-sniffer.git
cd wireshark-lite-packet-sniffer
