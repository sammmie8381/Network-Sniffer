# Network Packet Sniffer

A Python-based network packet sniffer that captures and analyzes network traffic in real-time. The program intercepts Ethernet frames and displays detailed information about IPv4 packets, including ICMP, TCP, and UDP segments.

## Features

- **Ethernet Frame Capture**: Displays source and destination MAC addresses and protocol types
- **IPv4 Packet Analysis**: Shows version, header length, TTL, protocol type, and IP addresses
- **ICMP Protocol Support**: Captures ICMP packets with type, code, and checksum information
- **TCP Segment Analysis**: Displays ports, sequence numbers, acknowledgments, and TCP flags (URG, ACK, PSH, RST, SYN, FIN)
- **UDP Segment Analysis**: Shows UDP ports and packet length
- **Formatted Output**: Organized and readable packet information with hierarchical display

## Requirements

- Python 3.x
- Linux operating system
- Root/sudo privileges (required for raw socket access)

## Installation

1. Clone or download this repository
2. Ensure you have Python 3 installed:
   ```bash
   python3 --version
   ```

## Usage

⚠️ **Important**: This program requires `sudo` to run because it needs raw socket access to capture network packets.

Run the sniffer with:
```bash
sudo python3 Packet-sniffer.py
```

### Output Example

The program will continuously capture and display packet information in the following format:

```
Ethernet Frame:
 - Destination: AA:BB:CC:DD:EE:FF, Source: 11:22:33:44:55:66, Protocol: 8
 - IPv4 Packet:
   - Version: 4, Header Length: 20, TTL: 64
   - Protocol: 6, Source: 192.168.1.100, Target: 192.168.1.1
   - TCP Segment:
     - Source Port: 54321, Destination Port: 443
     - Sequence: 1234567890, Acknowledgment: 9876543210
     - Flags:
       - URG: 0, ACK: 1, PSH: 1, RST: 0, SYN: 0, FIN: 0
```

## Exit

Press `Ctrl+C` to stop the packet sniffer.

## Security Note

This tool captures all network traffic on your machine. Use responsibly and only on networks you have permission to monitor.

## License

Feel free to use and modify as needed.
