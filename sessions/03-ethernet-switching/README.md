# Session 03: Ethernet and Switching Concepts

> [!CAUTION]
> **Collision Domain vs. Broadcast Domain:**
> - **Collision Domain**: A segment where two devices can cause a collision if they transmit at the same time. Hubs create one large collision domain; Switches create one per port.
> - **Broadcast Domain**: A segment where a broadcast message reaches all devices. Switches forward broadcasts; Routers block them (creating separate broadcast domains).

## 📚 Learning Objectives
By the end of this session, you will be able to:
- **Analyze** the Ethernet frame structure and MAC addressing.
- **Explain** the three-step forwarding process: Learning, Flooding, and Forwarding.
- **Differentiate** between Store-and-Forward and Cut-Through switching.
- **Understand** the impact of Collision and Broadcast domains on performance.
- **Implement** basic VLAN segmentation for network isolation.

---

## 🎯 Topics Covered

### 1. The Ethernet Frame
Ethernet is the most widely used LAN technology. It operates at the Data Link (Layer 2) and Physical (Layer 1) layers.

| Field | Size (Bytes) | Description |
| :--- | :--- | :--- |
| **Preamble / SFD** | 8 | Synchronizes timing for reception |
| **Dest MAC** | 6 | Destination hardware address |
| **Source MAC** | 6 | Source hardware address |
| **Type / Length** | 2 | Identifies the Upper Layer Protocol (e.g., IPv4) |
| **Data / Payload** | 46-1500 | The actual data being sent |
| **FCS** | 4 | Error detection (Cyclic Redundancy Check) |

### 2. Switch Forwarding Logic
Switches maintain a **MAC Address Table** to make intelligent forwarding decisions.

```mermaid
graph TD
    A[Frame Arrives] --> B{Source MAC in Table?}
    B -- No --> C[Learn: Add MAC + Port to Table]
    B -- Yes --> D[Update Timestamp]
    C --> E{Destination MAC in Table?}
    D --> E
    E -- No --> F[Flood: Send to all ports except source]
    E -- Yes --> G[Forward: Send to specific port]
```

### 3. MAC Addressing
- **Unicast**: One-to-one communication.
- **Multicast**: One-to-group communication (e.g., 01-00-5E...).
- **Broadcast**: One-to-all communication (FF-FF-FF-FF-FF-FF).

---

## 📖 Theory Notes
- [Ethernet Fundamentals](./theory/ethernet-fundamentals.md)
- [Switching Concepts](./theory/switching-concepts.md)
- [MAC Addressing and ARP](./theory/mac-addressing-arp.md)

## 🧪 Lab Exercises
- [Lab 00: Physical Connectivity and Auto-MDIX](./labs/lab00-physical-connectivity.md)
- [Lab 01: Switch Configuration](./labs/lab01-switch-config.md)
- [Lab 02: VLAN Configuration](./labs/lab02-vlan-config.md)

## 📝 Practice Questions
- [Quiz: Ethernet and Switching](./quiz/ethernet-switching-quiz.md)

## 🔗 Additional Resources
- [👨‍🏫 Lecturer Guide: Session 03](./LECTURER_GUIDE.md)
- [Ethernet Standards Reference](./resources/ethernet-standards.md)
- [Switch Commands Cheat Sheet](./resources/switch-commands.md)

---

## ⏱️ Estimated Time
| Activity | Duration |
| :--- | :--- |
| **Theory** | 75 minutes |
| **Labs** | 60 minutes |
| **Quiz** | 25 minutes |
| **Total** | **160 minutes** |

---

**Next Session:** [Session 04: IP Addressing and Subnetting](../04-ip-addressing/)
 