# 👨‍🏫 Lecturer Guide: Session 01

This guide is designed to help you deliver **Session 01: Introduction to Networking** effectively, whether in a classroom or a remote workshop.

## 🎯 Key Learning Outcomes to Emphasize
1.  **The "Why"**: Don't just explain what a network is; explain why we build them (Resource sharing, Cost reduction).
2.  **Scale Awareness**: Ensure students can distinguish between a LAN and a WAN by physical/geographical boundaries.
3.  **Topology Trade-offs**: Focus on **Star** (standard) vs. **Mesh** (high redundancy) as these are the most relevant today.

---

## 📅 Suggested Session Flow (90 Minutes)

### 1. Introduction & Hook (10 mins)
- Ask students: "What was the last thing you did that *didn't* require a network connection?"
- Discuss the role of MikroTik as a "Swiss Army Knife" for these connections.

### 2. Theory Presentation (35 mins)
- Use the **Topologies Mermaid Diagram** in the README to discuss failure points.
- Highlight the **MicroTik Connection** section in the theory notes to keep it certification-focused.
- **Discussion Point**: Why is "Security" now a core principle of networking rather than an afterthought?

### 3. Hands-on Lab (30 mins)
- Walk through **Lab 01: Network Discovery** together for the first two steps.
- **Tip**: Have a few students share their `ipconfig` results to show variety in IP addressing (e.g., 192.168.x.x vs 10.x.x.x).

### 4. Quiz & Wrap-up (15 mins)
- Use the Quiz as a competitive or collaborative activity.
- Preview the next session: **The OSI Model** (The "Grammar" of networking).

---

## ❓ Common Student Questions
| Question | Suggested Answer |
| :--- | :--- |
| **Why do we still learn about Bus topology?** | It helps understand how wireless (Wi-Fi) behaves as a shared medium, and it's the foundation of early Ethernet. |
| **Is the Internet a WAN?** | The Internet is the ultimate WAN—a global network of networks. |
| **Can a home router be a switch?** | Yes, most home MikroTik routers have a built-in switch chip that connects the LAN ports. |

---

## 💡 Teaching Tips
- **Analogies Work**: Compare a network to a postal system (Addresses, Envelopes, Routes).
- **Live Demo**: Open `Winbox` briefly just to show the "Neighbors" list to demonstrate discovery in a real MikroTik environment.
- **Encourage Curiosity**: If a student sees a device they don't recognize in their ARP table, help them research the MAC OUI.

---

**Back to Session:** [Session 01 README](../README.md)
