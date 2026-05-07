# IPv4 Addressing Fundamentals

> [!IMPORTANT]
> IP Addressing is the logical identification system for the Internet. In MikroTik RouterOS, almost every service (Firewall, Routing, VPN) depends on your ability to correctly assign and manage IP addresses.

## Structure of an IPv4 Address

An IPv4 address is a **32-bit binary number**, usually represented in **Dotted Decimal Notation** (e.g., `192.168.88.1`).

- **4 Octets**: Each octet is 8 bits (range 0-255).
- **Network Portion**: Identifies the network the host belongs to.
- **Host Portion**: Identifies the specific device on that network.

---

## 🛠️ MikroTik Context: Adding an IP
In MikroTik, you don't just add an IP; you add an **Address/Network** pair to an **Interface**.
```routeros
/ip address
add address=192.168.88.1/24 interface=ether1 network=192.168.88.0
```
> [!TIP]
> If you omit the `network` field in the CLI, RouterOS calculates it automatically based on the `/24` (CIDR) prefix.

---

## Public vs. Private IP Addresses

To conserve IP addresses, the **RFC 1918** defined private ranges that are not routable on the public internet:

| Range | Start Address | End Address |
| :--- | :--- | :--- |
| **Class A Private** | 10.0.0.0 | 10.255.255.255 |
| **Class B Private** | 172.16.0.0 | 172.31.255.255 |
| **Class C Private** | 192.168.0.0 | 192.168.255.255 |

---

## Special Addresses

- **Loopback (`127.0.0.1`)**: Used by a device to talk to itself.
- **APIPA (`169.254.x.x`)**: Automatically assigned when a DHCP server is not found.
- **Broadcast (`255.255.255.255`)**: A message sent to everyone on the local network.

---

## ⚠️ The Gateway
The **Default Gateway** is the IP address of the router interface that connects your local network to other networks (like the Internet). In a typical MikroTik setup, the router's LAN IP is the gateway for all connected devices.

---

**Next:** [Subnetting Concepts and Calculations](./subnetting-concepts.md)