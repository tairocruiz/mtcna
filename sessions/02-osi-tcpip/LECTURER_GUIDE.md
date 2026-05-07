# 👨‍🏫 Lecturer Guide: Session 02

This session is arguably the most theoretical but also the most important for developing a "Troubleshooting Mindset".

## 🎯 Key Learning Outcomes to Emphasize
1.  **Theory vs. Practice**: The OSI is for *design and troubleshooting*; TCP/IP is for *implementation*.
2.  **Layer Isolation**: Teach students to "think in layers". If they can't ping (L3), there's no point checking HTTP (L7).
3.  **PDUs**: Use the correct terminology (Segments, Packets, Frames). It makes them sound like professionals.

---

## 📅 Suggested Session Flow (125 Minutes)

### 1. The OSI Analogy (20 mins)
- Use the **Postal Service** analogy:
  - **L7-5**: The Letter and Envelope.
  - **L4**: The Shipping Method (Priority vs. Regular).
  - **L3**: The Address on the Envelope.
  - **L2**: The Truck or Plane carrying the mail.
  - **L1**: The Road or Flight Path.

### 2. Deep Dive: Layer by Layer (40 mins)
- Use the **MikroTik Context** provided in the theory notes.
- **Demo**: Open Winbox and show `IP -> Neighbors` (Layer 2) vs `IP -> Addresses` (Layer 3).

### 3. Hands-on: Wireshark (45 mins)
- Run **Lab 06** as a live demo if students don't have Wireshark installed.
- **Key Moment**: Show the **TCP 3-Way Handshake** (SYN, SYN-ACK, ACK). This is a common certification question.

### 4. Quiz & Review (20 mins)
- Focus on layer mapping questions (e.g., "At what layer does a Bridge operate?").

---

## ❓ Common Student Questions
| Question | Suggested Answer |
| :--- | :--- |
| **Why is Session/Presentation combined in TCP/IP?** | Because modern applications (like browsers) handle encryption and session management themselves within the application code. |
| **Where does the 'Router' live?** | Routers are Layer 3 devices because they make decisions based on IP addresses. |
| **What layer is Wi-Fi?** | Wi-Fi (802.11) is Layer 2 (Data Link) and Layer 1 (Physical). |

---

## 💡 Teaching Tips
- **Live Packet Capture**: Nothing beats seeing real data move. If you have a MikroTik router, use the `/tool sniffer` and stream it to Wireshark.
- **Mnemonics**: Let students come up with their own if they don't like the "Sausage Pizza" one.
- **Layer 8**: Mention the unofficial "Layer 8" (The User/Politics) for a bit of humor and realism.

---

**Back to Session:** [Session 02 README](../README.md)
