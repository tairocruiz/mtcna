# 👨‍🏫 Lecturer Guide: Session 05

Routing is where students start to see the "Big Picture" of how the Internet actually works.

## 🎯 Key Learning Outcomes to Emphasize
1.  **Logical Mapping**: A router is just a map-reader. If a destination isn't on the map, the packet is lost.
2.  **Longest Prefix Match**: This is a critical exam topic. The router always chooses the *most specific* route (e.g., `/24` over `/16`).
3.  **Next-Hop Reachability**: Explain that a route is useless if the router doesn't know how to reach the gateway.

---

## 📅 Suggested Session Flow (125 Minutes)

### 1. Routing vs. Switching (20 mins)
- Use the **Comparison Table** in the theory notes.
- **Analogy**: A Switch is like the hallways in a building; a Router is the road between buildings.

### 2. The Routing Table (40 mins)
- **Live Demo**: Open `IP -> Routes` in Winbox. 
- Explain the flags: 
  - `A`: Active
  - `S`: Static
  - `D`: Dynamic
  - `C`: Connected
  - `+`: ECMP (Equal Cost Multi-Path)

### 3. Static Routing Lab (45 mins)
- Guide students through configuring a static route between two virtual routers.
- **Challenge**: Have them create a "Floating Static Route" by disabling the main interface and watching the backup route take over.

### 4. Review & Quiz (20 mins)
- Focus on "Path Selection" scenarios (Longest Match vs. AD).

---

## ❓ Common Student Questions
| Question | Suggested Answer |
| :--- | :--- |
| **What is a "Gateway of Last Resort"?** | It's the Default Route (`0.0.0.0/0`). It's where the router sends everything it doesn't have a specific map for. |
| **Can I have two gateways for one route?** | Yes, this is called **ECMP**. MikroTik will balance traffic between them. |
| **Why is my static route blue in Winbox?** | It means the route is **Inactive** (usually because the gateway is unreachable). |

---

## 💡 Teaching Tips
- **The GPS Analogy**: Routing is like a GPS. If the bridge is out, the GPS (Router) needs to find a new path.
- **Trace the Packet**: Literally draw a packet on the board and show how the Source/Dest MACs change at every hop, but the IPs stay the same.
- **Check Gateway**: Demonstrate how `check-gateway=ping` can automatically failover a connection.

---

**Back to Session:** [Session 05 README](../README.md)
