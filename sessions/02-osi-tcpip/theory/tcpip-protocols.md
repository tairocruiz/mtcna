# TCP/IP Protocol Suite

> [!IMPORTANT]
> While the OSI model is great for theory, **TCP/IP** is the actual protocol suite that runs the Internet. Every MikroTik router is essentially a TCP/IP processing engine.

## The 4-Layer TCP/IP Model

The TCP/IP model simplifies the 7 OSI layers into 4 practical layers.

### 4. Application Layer
- **OSI Equivalent**: Layers 7, 6, 5.
- **Purpose**: Handles high-level protocols, issues of representation, encoding, and dialog control.
- **Protocols**: HTTP, DNS, SNMP, FTP, BGP.
- **MikroTik Context**: When you enable **WWW** or **Winbox** services in `IP -> Services`, you are managing Application Layer access.

### 3. Transport Layer
- **OSI Equivalent**: Layer 4.
- **Purpose**: End-to-end data transfer, flow control, and error correction.
- **Protocols**: 
  - **TCP**: Connection-oriented, reliable (used for Winbox, WebFig).
  - **UDP**: Connectionless, fast (used for DNS, VoIP, Streaming).
- **MikroTik Context**: The **Connection Tracker** in the Firewall tracks these states (`established`, `related`, `new`, `invalid`).

### 2. Internet Layer
- **OSI Equivalent**: Layer 3.
- **Purpose**: Routing packets across networks.
- **Protocols**: IP (v4/v6), ICMP, ARP.
- **MikroTik Context**: This is where **Routing** happens. The `IP -> Routes` menu is the primary interface for this layer.

### 1. Network Access Layer
- **OSI Equivalent**: Layers 2, 1.
- **Purpose**: Physical transmission of data and hardware addressing.
- **Protocols**: Ethernet, Wi-Fi, PPP.
- **MikroTik Context**: The **Ethernet** interfaces, **SFP** ports, and **Wireless** cards.

---

## 📅 TCP vs. UDP: A Quick Comparison

| Feature | TCP (Transmission Control) | UDP (User Datagram) |
| :--- | :--- | :--- |
| **Reliability** | High (Acknowledgements) | Low (Best Effort) |
| **Speed** | Slower (Overhead) | Faster (Low Overhead) |
| **Connection** | Connection-Oriented | Connectionless |
| **Use Case** | Web, Email, File Transfer | VoIP, Video, DNS |

---

## 💡 The "Connection Tracking" Secret
MikroTik's performance often depends on the **Connection Tracker**.
- If enabled, the router remembers every TCP/UDP stream.
- If disabled (via `No Track` in Raw Firewall), the router becomes a "stateless" packet pusher, which is faster but less secure.

---

**Next:** [QUIC Protocol Deep Dive](./quic-protocol.md)