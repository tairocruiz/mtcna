# Session 05: Routing Fundamentals

> [!TIP]
> **Administrative Distance (AD):**
> When a router learns about the same network via different sources, it uses AD to determine which one is more trustworthy. Lower AD wins!
> - **Directly Connected**: 0
> - **Static Route**: 1
> - **OSPF**: 110
> - **RIP**: 120

## 📚 Learning Objectives
By the end of this session, you will be able to:
- **Understand** the "Next-Hop" logic used by routers to forward packets.
- **Explain** how the routing table is built and maintained.
- **Configure** static and default routes for manual path control.
- **Evaluate** path selection based on Longest Match, AD, and Metric.
- **Differentiate** between Distance Vector and Link State routing protocols.

---

## 🎯 Topics Covered

### 1. Routing vs. Switching
| Feature | Switching (Layer 2) | Routing (Layer 3) |
| :--- | :--- | :--- |
| **Logic** | MAC Address Table | Routing Table |
| **PDU** | Frame | Packet |
| **Hardware** | Switches | Routers |
| **Address** | MAC Address (Physical) | IP Address (Logical) |
| **Broadcast** | Forwards broadcasts | Stops broadcasts |

### 2. Path Selection Process
How a router decides which way to send a packet:

```mermaid
graph TD
    A[Packet Arrives] --> B{Longest Match?}
    B -- Yes --> C[Match Found]
    B -- No --> D[Check Default Route]
    C --> E{Multiple Matches?}
    E -- Yes --> F{Lowest Administrative Distance?}
    E -- No --> G[Forward Packet]
    F -- Yes --> H{Lowest Metric?}
    F -- No --> I[Use Best AD]
    H --> J[Use Best Metric]
```

### 3. Route Types
- **Connected**: Directly attached networks.
- **Static**: Manually configured by the administrator.
- **Dynamic**: Learned automatically via protocols (OSPF, RIP, BGP).
- **Default**: The "Gateway of Last Resort" (0.0.0.0/0).

---

## 📖 Theory Notes
- [Routing Fundamentals](./theory/routing-fundamentals.md)
- [Static Routing Configuration](./theory/static-routing.md)
- [Dynamic Routing Protocols](./theory/dynamic-routing.md)

## 🧪 Lab Exercises
- [Lab 01: Static Route Configuration](./labs/lab01-static-routes.md)
- [Lab 02: Routing Table Analysis](./labs/lab02-routing-table.md)
- [Lab 03: Basic OSPF Configuration](./labs/lab03-ospf-basics.md)
- [Lab 04: Troubleshooting Routing Loops](./labs/lab04-troubleshooting-loops.md)

## 📝 Practice Questions
- [Quiz: Routing Fundamentals](./quiz/routing-basics-quiz.md)

## 🔗 Additional Resources
- [👨‍🏫 Lecturer Guide: Session 05](./LECTURER_GUIDE.md)
- [Routing Protocols Comparison](./resources/routing-protocols.md)
- [Administrative Distance Cheat Sheet](./resources/ad-cheat-sheet.md)

---

## ⏱️ Estimated Time
| Activity | Duration |
| :--- | :--- |
| **Theory** | 60 minutes |
| **Labs** | 45 minutes |
| **Quiz** | 20 minutes |
| **Total** | **125 minutes** |

---

**Next Session:** [Session 06: Introduction to MikroTik and RouterOS](../06-mikrotik-intro/)
 