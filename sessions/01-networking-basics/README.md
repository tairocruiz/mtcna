# Session 01: Introduction to Networking

> [!IMPORTANT]
> Computer networking is the backbone of modern technology. Understanding its core principles is essential for any IT professional, especially when working with versatile systems like MikroTik RouterOS.

## 📚 Learning Objectives
By the end of this session, you will be able to:
- **Understand** the fundamental purpose of computer networking.
- **Identify** network types: PAN, LAN, MAN, and WAN.
- **Recognize** hardware components (End vs. Intermediary devices).
- **Visualize** various network topologies and their trade-offs.
- **Master** basic terminology: Bandwidth, Latency, and Protocols.

---

## 🎯 Topics Covered

### 1. What is Computer Networking?
Networking is the practice of connecting computers and other devices together to share resources and information.
- **Purpose**: Resource sharing, communication, data storage, and security.
- **Evolution**: From mainframe terminals to the globally interconnected Internet.

### 2. Types of Networks
Networks are often categorized by their geographical scale:
| Type | Description | Example |
| :--- | :--- | :--- |
| **PAN** | Personal Area Network | Bluetooth connection between phone and watch |
| **LAN** | Local Area Network | Home or office network |
| **MAN** | Metropolitan Area Network | City-wide network (e.g., fiber optics across a campus) |
| **WAN** | Wide Area Network | The Internet or globally connected offices |

### 3. Network Topologies
The physical or logical arrangement of devices in a network.

```mermaid
graph TD
    subgraph Topologies
    Bus[Bus: Single backbone cable]
    Star[Star: Central hub or switch]
    Mesh[Mesh: Multiple redundant paths]
    Ring[Ring: Circular path]
    end
    
    Star --- Device1
    Star --- Device2
    Star --- Device3
    
    Mesh --- M1
    Mesh --- M2
    Mesh --- M3
    M1 --- M2
    M2 --- M3
    M3 --- M1
```

### 4. Network Components
- **End Devices**: The source or destination of a message (PCs, Servers, VoIP Phones).
- **Intermediary Devices**: Connect end devices or networks (Routers, Switches, Firewalls).
- **Network Media**: The path for message travel (Copper, Fiber, Wireless).

---

## 📖 Theory Notes
- [Networking Fundamentals](./theory/networking-fundamentals.md)
- [Network Types and Topologies](./theory/network-types-topologies.md)
- [Network Media and Cabling](./theory/network-media-cabling.md)
- [Network Components](./theory/network-components.md)

## 🧪 Lab Exercises
- [Lab 01: Network Discovery](./labs/lab01-network-discovery.md)
- [Lab 02: Identifying Network Components](./labs/lab02-identify-components.md)
- [Lab 03: UTP Cable Testing and Termination](./labs/lab03-utp-cable-testing.md)
- [Lab 04: Network Device Identification](./labs/lab04-device-identification.md)

## 📝 Practice Questions
- [Quiz: Networking Basics](./quiz/networking-basics-quiz.md)

## 🔗 Additional Resources
- [👨‍🏫 Lecturer Guide: Session 01](./LECTURER_GUIDE.md)
- [Glossary of Terms](./resources/glossary.md)
- [Recommended Reading](./resources/reading-list.md)

---

## ⏱️ Estimated Time
| Activity | Duration |
| :--- | :--- |
| **Theory** | 45 minutes |
| **Labs** | 30 minutes |
| **Quiz** | 15 minutes |
| **Total** | **90 minutes** |

---

**Next Session:** [Session 02: OSI Model and TCP/IP Stack](../02-osi-tcpip/)