# Session 04: IP Addressing and Subnetting

> [!NOTE]
> **Reserved Addresses:**
> In every subnet, two addresses are reserved and cannot be assigned to hosts:
> 1. **Network Address**: The first address in the range (Host bits are all 0).
> 2. **Broadcast Address**: The last address in the range (Host bits are all 1).

## 📚 Learning Objectives
By the end of this session, you will be able to:
- **Deconstruct** IPv4 addresses into Network and Host portions.
- **Calculate** subnets using CIDR notation and binary math.
- **Identify** valid host ranges and broadcast addresses for any prefix.
- **Apply** Variable Length Subnet Masking (VLSM) for efficient IP allocation.
- **Design** a scalable IP addressing scheme for an organization.

---

## 🎯 Topics Covered

### 1. IPv4 Address Classes (Legacy)
While we use CIDR today, understanding classes is fundamental:
| Class | First Octet Range | Default Mask | Use Case |
| :--- | :--- | :--- | :--- |
| **A** | 1 - 126 | 255.0.0.0 (/8) | Large Networks |
| **B** | 128 - 191 | 255.255.0.0 (/16) | Medium Networks |
| **C** | 192 - 223 | 255.255.255.0 (/24) | Small Networks |

### 2. Subnetting Cheat Sheet
| CIDR | Subnet Mask | Total Hosts | Usable Hosts |
| :--- | :--- | :--- | :--- |
| **/30** | 255.255.255.252 | 4 | 2 |
| **/29** | 255.255.255.248 | 8 | 6 |
| **/28** | 255.255.255.240 | 16 | 14 |
| **/27** | 255.255.255.224 | 32 | 30 |
| **/26** | 255.255.255.192 | 64 | 62 |
| **/25** | 255.255.255.128 | 128 | 126 |
| **/24** | 255.255.255.0 | 256 | 254 |

### 3. Calculation Flowchart

```mermaid
graph TD
    Start[Target Subnet Size?] --> Hosts[Needed Hosts + 2]
    Hosts --> Power[Find nearest power of 2: 2^n]
    Power --> HostBits[n = Number of Host Bits]
    HostBits --> MaskBits[32 - n = Prefix Length /]
    MaskBits --> Calc[Calculate Network & Broadcast]
```

---

## 📖 Theory Notes
- [IPv4 Addressing Fundamentals](./theory/ipv4-fundamentals.md)
- [Subnetting Concepts and Calculations](./theory/subnetting-concepts.md)
- [VLSM and Advanced Subnetting](./theory/vlsm-advanced-subnetting.md)

## 🧪 Lab Exercises
- [Lab 01: Subnetting Calculations](./labs/lab01-subnetting-calc.md)
- [Lab 02: VLSM Design](./labs/lab02-vlsm-design.md)

## 📝 Practice Questions
- [Quiz: IP Addressing and Subnetting](./quiz/ip-addressing-quiz.md)

## 🔗 Additional Resources
- [👨‍🏫 Lecturer Guide: Session 04](./LECTURER_GUIDE.md)
- [Subnetting Calculator Reference](./resources/subnetting-calculator.md)
- [IP Address Cheat Sheet](./resources/ip-cheat-sheet.md)

---

## ⏱️ Estimated Time
| Activity | Duration |
| :--- | :--- |
| **Theory** | 90 minutes |
| **Labs** | 75 minutes |
| **Quiz** | 30 minutes |
| **Total** | **195 minutes** |

---

**Next Session:** [Session 05: Routing Fundamentals](../05-routing-basics/)
 