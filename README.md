# Network Security Toolkit

A collection of standalone Python CLI tools for network reconnaissance,
traffic analysis, lightweight intrusion detection, and security utilities.
Each tool is independent, documented, and covered by unit tests.

> ⚠️ **Authorized use only.** These tools are for use on networks and systems
> you own or have explicit written authorization to test. Unauthorized
> scanning, sniffing, or monitoring may violate the U.S. Computer Fraud and
> Abuse Act (CFAA) or equivalent laws in your jurisdiction. You are
> responsible for how you use this code.

## Tools

| Tool | Category | Description |
|---|---|---|
| [`port_scanner.py`](tools/port_scanner.py) | Scanning | Threaded TCP connect-scan with banner grabbing, JSON/CSV export |
| [`subnet_mapper.py`](tools/subnet_mapper.py) | Scanning | ICMP ping sweep or ARP scan to discover live hosts on a subnet |
| [`packet_sniffer.py`](tools/packet_sniffer.py) | Traffic analysis | Live packet capture with BPF filtering, protocol summaries, pcap export |
| [`log_analyzer.py`](tools/log_analyzer.py) | Traffic analysis | Parses SSH auth logs and web access logs to flag brute-force / abusive IPs |
| [`ids_lite.py`](tools/ids_lite.py) | Defensive/monitoring | Heuristic port-scan and traffic-flood detection, live or from a `.pcap` |
| [`password_checker.py`](tools/password_checker.py) | Utility | Entropy-based password strength scoring with pattern and blocklist checks |
| [`hash_cert_tools.py`](tools/hash_cert_tools.py) | Utility | File hashing/verification (md5/sha1/sha256/sha512) and TLS cert inspection |

## Installation

```bash
git clone <this-repo>
cd network-security-toolkit
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

`packet_sniffer.py` and the live-capture mode of `ids_lite.py` require
[scapy](https://scapy.net/) and typically need root/administrator
privileges to open raw sockets. Every other tool uses only the Python
standard library.

## Usage examples

```bash
# Port scan
python tools/port_scanner.py -t 192.168.1.10 -p 1-1024 --banner -o results.json

# Discover live hosts on a subnet
python tools/subnet_mapper.py -n 192.168.1.0/24 --threads 50

# Capture traffic on an interface (needs sudo)
sudo python tools/packet_sniffer.py -i eth0 -f "tcp port 443" -c 200 --save cap.pcap

# Look for brute-force attempts in an auth log
python tools/log_analyzer.py --auth-log /var/log/auth.log --threshold 5

# Watch an interface for port scans / floods (needs sudo)
sudo python tools/ids_lite.py --iface eth0 --scan-threshold 15

# Or analyze a saved capture offline
python tools/ids_lite.py --pcap cap.pcap

# Check a password's strength
python tools/password_checker.py --stdin

# Hash a file and verify against a known value
python tools/hash_cert_tools.py hash -f installer.exe --algo sha256 --verify <expected_hash>

# Inspect a site's TLS certificate
python tools/hash_cert_tools.py cert -H example.com
```

Every tool supports `-h/--help` for the full list of flags.

## Running the tests

```bash
pip install pytest
pytest tests/ -v
```

The test suite covers the pure-logic parts of every tool (parsing,
scoring, detection heuristics) without requiring root privileges, live
network access, or scapy for the modules that don't need it.

## Project layout

```
network-security-toolkit/
├── tools/                 # Each file is a standalone, runnable CLI tool
│   ├── port_scanner.py
│   ├── subnet_mapper.py
│   ├── packet_sniffer.py
│   ├── log_analyzer.py
│   ├── ids_lite.py
│   ├── password_checker.py
│   └── hash_cert_tools.py
├── tests/                 # pytest unit tests, mirroring tools/
├── requirements.txt
└── README.md
```

## License

MIT — see [LICENSE](LICENSE).
# network-security-toolkit-2
