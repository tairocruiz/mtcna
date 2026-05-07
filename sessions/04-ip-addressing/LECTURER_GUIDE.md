# 👨‍🏫 Lecturer Guide: Session 04

Subnetting is often the "hurdle" for many students. Your goal is to make it approachable and practical.

## 🎯 Key Learning Outcomes to Emphasize
1.  **Binary Logic**: Students don't need to be math geniuses, but they *must* understand that a mask is just a sequence of 1s and 0s.
2.  **Usable Range**: Always subtract the Network and Broadcast addresses. This is a common exam "trick".
3.  **CIDR Shorthand**: Ensure they are comfortable with `/24`, `/30`, and `/32` as these are used constantly in RouterOS.

---

## 📅 Suggested Session Flow (195 Minutes)

### 1. IPv4 Structure (30 mins)
- Use a whiteboard to show binary-to-decimal conversion.
- **Discussion**: Why are we running out of IPv4 addresses? (Introduction to NAT).

### 2. Subnetting "The Magic Number" (60 mins)
- Teach the **Magic Number** method from the theory notes. 
- Do 3 examples together: `/25`, `/28`, and `/30`.
- **Key Point**: Explain why `/30` is the standard for point-to-point links between routers.

### 3. Lab: Subnetting Calculations (75 mins)
- Let students work through **Lab 01**. 
- Walk around and help those struggling with the binary math. 
- **Tool Tip**: Show them an online subnet calculator *after* they've done it manually.

### 4. Quiz & Review (30 mins)
- Focus on "What is the broadcast address of X.X.X.X/Y?" type questions.

---

## ❓ Common Student Questions
| Question | Suggested Answer |
| :--- | :--- |
| **What is a /32 address?** | It's a "single host" mask. Often used for **Loopback** addresses or specific firewall rules. |
| **Why can't I use the first and last address?** | The first is the "Name" of the network; the last is the "Megaphone" (broadcast) for the network. |
| **Is IPv6 subnetting different?** | The principle is the same, but the numbers are much larger (Hexadecimal). We'll cover that later. |

---

## 💡 Teaching Tips
- **The Cake Analogy**: A network is a cake. Subnetting is cutting it into equal pieces.
- **RouterOS Demo**: Show `IP -> Addresses`. Point out how RouterOS highlights the `Network` address automatically.
- **Finger Counting**: Use the powers of 2 (128, 64, 32, 16, 8, 4, 2, 1) on your fingers to help with mental math.

---

**Back to Session:** [Session 04 README](../README.md)
