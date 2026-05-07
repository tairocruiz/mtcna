# 👨‍🏫 Lecturer Guide: Session 03

This session moves from theoretical models to the physical reality of how data moves across a wire and through a switch.

## 🎯 Key Learning Outcomes to Emphasize
1.  **MAC vs. IP**: Reinforce that switches don't care about IP addresses. They only see MAC addresses.
2.  **Hardware Offloading**: This is a "Killer Feature" for MikroTik. Explain why we want the `H` flag in the bridge host list.
3.  **VLANs (Introduction)**: Briefly mention that VLANs are just "virtual switches" inside a physical one.

---

## 📅 Suggested Session Flow (160 Minutes)

### 1. The Ethernet Frame (30 mins)
- Use a physical UTP cable as a prop.
- Explain the **Preamble** as "The switch clearing its throat" before speaking.
- **Discussion**: Why do we need the FCS (Frame Check Sequence)? (To drop corrupted data before it hits the CPU).

### 2. Switching Logic Demo (45 mins)
- **Live Demo**: Open `Bridge -> Hosts` in Winbox. 
- Show how the list populates as devices communicate. 
- Explain "Aging Time" (how long a MAC stays in the table).

### 3. Hardware vs. Software Switching (30 mins)
- Explain the CPU bottleneck.
- **Visual**: Compare a 4-lane highway (Switch Chip) to a single-lane toll booth (CPU).

### 4. Labs: Basic Bridge Setup (55 mins)
- Guide students through creating a Bridge and adding ports.
- **Tip**: Show them how to check if a port is in "Forwarding" state.

---

## ❓ Common Student Questions
| Question | Suggested Answer |
| :--- | :--- |
| **Why does my bridge have a MAC address?** | Because the MikroTik itself needs a MAC to communicate at Layer 2 (e.g., for Winbox or management). |
| **Is a Bridge just a Hub?** | No! A Hub is "Layer 1" (repeats everything). A Bridge is "Layer 2" (learns and filters). |
| **What happens if the MAC table is full?** | The switch usually starts acting like a Hub (flooding everything) or drops new entries depending on its design. |

---

## 💡 Teaching Tips
- **The "Ping" trace**: Have students ping each other and watch the Bridge Host list in Winbox update in real-time.
- **Wireshark**: Show a broadcast packet (FF:FF:FF:FF:FF:FF) and explain why every device on the bridge "hears" it.

---

**Back to Session:** [Session 03 README](../README.md)
