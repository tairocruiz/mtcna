# Session 02: OSI Model and TCP/IP Stack

> [!TIP]
> **Mnemonic for OSI Layers (Top to Bottom):**
> **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
> (Application, Presentation, Session, Transport, Network, Data Link, Physical)

## 📚 Learning Objectives
By the end of this session, you will be able to:
- **Visualize** the 7-layer OSI model and its practical applications.
- **Compare** the OSI model with the simplified 4-layer TCP/IP stack.
- **Identify** which protocols (IP, TCP, HTTP) operate at which layers.
- **Understand** the "Encapsulation" process as data moves through the stack.
- **Master** Protocol Data Units (PDUs) terminology.

---

## 🎯 Topics Covered

### 1. OSI vs. TCP/IP Models
The OSI model is a theoretical framework, while TCP/IP is the practical implementation used in today's networks.

```mermaid
graph LR
    subgraph OSI_Model [OSI 7 Layers]
        L7[Application]
        L6[Presentation]
        L5[Session]
        L4[Transport]
        L3[Network]
        L2[Data Link]
        L1[Physical]
    end

    subgraph TCPIP_Model [TCP/IP 4 Layers]
        T4[Application]
        T3[Transport]
        T2[Internet]
        T1[Network Access]
    end

    L7 --- T4
    L6 --- T4
    L5 --- T4
    L4 --- T3
    L3 --- T2
    L2 --- T1
    L1 --- T1
```

### 2. Protocol Data Units (PDUs)
As data travels down the layers, headers are added. Each layer refers to the data by a specific name:

| Layer | PDU Name | Examples |
| :--- | :--- | :--- |
| **Application** | Data | HTTP, FTP, DNS |
| **Transport** | Segment (TCP) / Datagram (UDP) | Port Numbers |
| **Network** | Packet | IP Addresses, ICMP |
| **Data Link** | Frame | MAC Addresses, Ethernet |
| **Physical** | Bits | Voltage, Light, Radio Waves |

### 3. Data Encapsulation
The process of wrapping data with protocol information at each layer.
- **Encapsulation**: Moving down (sending).
- **De-encapsulation**: Moving up (receiving).

---

## 📖 Theory Notes
- [OSI Model Deep Dive](./theory/osi-model.md)
- [TCP/IP Protocol Suite](./theory/tcpip-protocols.md)
- [QUIC Protocol Deep Dive](./theory/quic-protocol.md)
- [Data Encapsulation Process](./theory/data-encapsulation.md)

## 🧪 Lab Exercises
- [Lab 08: Protocol Analysis](./labs/lab08-protocol-analysis.md)
- [Lab 09: Wireshark Packet Capture](./labs/lab09-wireshark.md)
- [Lab 10: Data Encapsulation Simulation](./labs/lab10-data-encapsulation-simulation.md)
- [Lab 11: Protocol Analysis with Wireshark](./labs/lab11-wireshark-analysis.md)
- [Lab 12: Network Performance Analysis](./labs/lab12-performance-analysis.md)

## 📝 Practice Questions
- [Quiz: OSI Model and TCP/IP](./quiz/osi-tcpip-quiz.md)

## 🔗 Additional Resources
- [Protocol Reference Guide](./resources/protocol-reference.md)
- [Layer Functions Cheat Sheet](./resources/layer-functions.md)

---

## ⏱️ Estimated Time
| Activity | Duration |
| :--- | :--- |
| **Theory** | 60 minutes |
| **Labs** | 45 minutes |
| **Quiz** | 20 minutes |
| **Total** | **125 minutes** |

---

**Next Session:** [Session 03: Ethernet and Switching Concepts](../03-ethernet-switching/)
 