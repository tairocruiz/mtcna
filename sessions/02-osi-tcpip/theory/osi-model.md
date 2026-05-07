# OSI Model Deep Dive

> [!IMPORTANT]
> The OSI (Open Systems Interconnection) model is the universal language of computer networking. It allows different systems to communicate regardless of their underlying architecture. In the MTCNA track, this is the most critical theoretical framework you will learn.

## The 7 Layers of OSI

Networking professionals use the OSI model to troubleshoot complex issues by "isolating the layer" where the problem occurs.

### 7. Application Layer
- **Purpose**: Interface between the human and the network.
- **Functions**: User interface for network services, authentication, and authorization.
- **Protocols**: HTTP, DNS, FTP, SMTP.
- **MikroTik Context**: When you configure a **DNS Server** or **Web Proxy** in RouterOS, you are working at Layer 7.

### 6. Presentation Layer
- **Purpose**: Data formatting, encryption, and compression.
- **Functions**: Ensuring data is readable by the receiving system (ASCII, JPEG, SSL/TLS).
- **MikroTik Context**: **SSL/TLS** encryption for the WebFig interface or **API-SSL** happens here.

### 5. Session Layer
- **Purpose**: Establishing, managing, and terminating sessions.
- **Functions**: Synchronization, checkpointing, and recovery.
- **MikroTik Context**: Managing **PPPoE** sessions or user login states in the **Hotspot** service.

### 4. Transport Layer
- **Purpose**: End-to-end communication and error recovery.
- **Functions**: Segmentation, flow control, and port addressing.
- **Protocols**: TCP (Reliable), UDP (Fast), QUIC.
- **MikroTik Context**: **Firewall Filter Rules** often use Port Numbers (80, 443, 8291 for Winbox) which are Layer 4 identifiers.

### 3. Network Layer
- **Purpose**: Logical addressing and routing.
- **Functions**: Routing, path determination, and logical addressing (IP).
- **Protocols**: IP (IPv4/IPv6), ICMP, OSPF, BGP.
- **MikroTik Context**: This is the heart of a router. **Routing Tables**, **IP Addresses**, and **Static Routes** live here.

### 2. Data Link Layer
- **Purpose**: Physical addressing (MAC) and hardware-to-hardware communication.
- **Functions**: Error detection (CRC), framing, and media access control.
- **MikroTik Context**: **Bridges**, **Switches**, and **VLANs** operate at Layer 2.

### 1. Physical Layer
- **Purpose**: Transmission of raw bits over a medium.
- **Functions**: Bit transmission, signal encoding, and physical topology.
- **MikroTik Context**: The **Ethernet ports**, **SFP modules**, **Cables**, and **Wireless frequencies** you configure in the `Wireless` menu.

---

## 💡 Pro Tip: Troubleshooting with OSI
When a network is down, start from the bottom:
1. **Layer 1 (Physical)**: Is the cable plugged in? (Check `Interfaces` tab in Winbox for 'R' status).
2. **Layer 2 (Data Link)**: Can I see the neighbor? (Check `IP` -> `Neighbors` in Winbox).
3. **Layer 3 (Network)**: Can I ping the Gateway IP?
4. **Layer 4-7 (App/Service)**: Is the port open? Is the service (e.g., DNS) running?

---

## 📅 PDU (Protocol Data Unit) Reference
| Layer | PDU Name | Identifier |
| :--- | :--- | :--- |
| **Layer 7-5** | Data | Service Port |
| **Layer 4** | Segment (TCP) / Datagram (UDP) | Port Number |
| **Layer 3** | Packet | IP Address |
| **Layer 2** | Frame | MAC Address |
| **Layer 1** | Bits | Voltage / Light |

---

## Mnemonics to Remember the Layers

| Direction | Mnemonic | Layers (7 to 1) |
| :--- | :--- | :--- |
| **Top-Down** | **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing | App, Pres, Sess, Tran, Net, Data, Phys |
| **Bottom-Up** | **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way | Phys, Data, Net, Tran, Sess, Pres, App |

---

## Summary
The OSI model provides a systematic approach to understanding network communication. Each layer has specific responsibilities and interacts with adjacent layers to ensure reliable data transmission. Understanding this model is fundamental to network troubleshooting and design.

**Next:** [TCP/IP Protocol Suite](./tcpip-protocols.md)
 