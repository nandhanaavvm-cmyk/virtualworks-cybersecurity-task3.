# Task 3: Networking & Reconnaissance

## Objective
Understand core networking concepts (IP addresses, DNS, ports, and protocols) and perform basic passive and active reconnaissance on an authorized target domain (`example.com`) using standard command-line tools.

---

## 1. Fundamental Networking Concepts

* **IP Address:** A unique numerical label assigned to every device connected to a network so data can be routed to the right destination (e.g., IPv4 like `93.184.216.34` or IPv6).
* **DNS (Domain Name System):** Acts like the internet's phonebook by translating human-readable domain names (such as `example.com`) into machine-readable IP addresses.
* **Ports:** Logical endpoints on a system that identify specific network services or applications running on a host (e.g., Port `80` for HTTP, Port `443` for HTTPS, Port `22` for SSH).
* **Protocols:** Rules that govern how data is transmitted across a network:
  * **TCP (Transmission Control Protocol):** Connection-oriented protocol that ensures reliable, ordered delivery of packets (used for web browsing, SSH, email).
  * **UDP (User Datagram Protocol):** Connectionless protocol that sends data faster without delivery guarantees (used for DNS lookups, streaming, VoIP).

---

## 2. Reconnaissance Commands & Observations

> **Scope & Ethics Note:** All checks below were run strictly on `example.com`, a public domain reserved for documentation and testing purposes.

### A. Connectivity Check (`ping`)
**Command:**
```bash
ping -c 4 example.com
