# Subnetting Concepts and Calculations

> [!IMPORTANT]
> Subnetting is the process of dividing a large network into smaller, manageable sub-networks (subnets). It is a vital skill for reducing broadcast traffic and improving network security.

## The Subnet Mask

The Subnet Mask tells the computer which part of the IP address is the **Network** and which part is the **Host**.

- **CIDR Notation**: A shorthand way of writing masks (e.g., `/24` instead of `255.255.255.0`).
- **Binary View**: The mask is a string of continuous `1`s followed by `0`s. 
  - `/24` = `11111111.11111111.11111111.00000000`

---

## 🛠️ The "Magic Number" Method
To calculate subnets quickly without a calculator:
1. **Find the Prefix**: e.g., `/27`.
2. **Identify the Octet**: For `/27`, it's the 4th octet (bits 25-32).
3. **Calculate the bits in that octet**: $27 - 24 = 3$ bits.
4. **The Magic Number**: $256 - \text{Subnet Value}$. 
   - 3 bits = `128+64+32 = 224`. 
   - $Magic Number = 256 - 224 = 32$.
5. **The Networks**: 0, 32, 64, 96, 128, etc.

---

## 📅 Usable Host Calculation
In every subnet, two addresses are reserved:
- **Network ID**: The very first address.
- **Broadcast Address**: The very last address.

**Formula**: $2^n - 2$ (where $n$ is the number of host bits).

| Prefix | Mask | Total Hosts | Usable Hosts |
| :--- | :--- | :--- | :--- |
| **/30** | 255.255.255.252 | 4 | 2 (Point-to-Point) |
| **/29** | 255.255.255.248 | 8 | 6 |
| **/24** | 255.255.255.0 | 256 | 254 |

---

## 💡 Why Subnet in MikroTik?
1. **Security**: Keep Guest Wi-Fi traffic away from the Office LAN.
2. **Performance**: Smaller broadcast domains mean less "background noise" for your CPU.
3. **Organization**: Assign specific ranges to specific departments or services (Hotspot, VoIP).

---

**Next:** [VLSM and Advanced Subnetting](./vlsm-advanced-subnetting.md)