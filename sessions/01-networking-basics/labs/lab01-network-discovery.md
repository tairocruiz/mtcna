# Lab 01: Network Discovery

> [!IMPORTANT]
> This lab focuses on exploration. You cannot "break" your network by running these commands, so feel free to explore the output in detail.

## 🎯 Objective
Learn to identify and explore your local network using built-in operating system tools.

## 🛠️ Prerequisites
- Computer with Windows, macOS, or Linux
- Network connection (wired or wireless)
- Basic command line knowledge (Terminal / CMD)

---

## 📋 Lab Steps

### Step 1: Identify Your Network Interface
Discover your network adapters and their configuration.

#### Windows:
```cmd
ipconfig /all
```

#### macOS/Linux:
```bash
ip addr show
# or
ifconfig
```

**Questions:**
1. How many network interfaces do you have?
2. What is your IP address?
3. What is your subnet mask?

---

### Step 2: Discover Network Neighbors
Find other devices on your local network (ARP Cache).

#### Windows / macOS / Linux:
```bash
arp -a
```

**Questions:**
1. How many devices are visible in your ARP table?
2. Can you identify the Gateway MAC address?

---

### Step 3: Test Network Connectivity
Test connectivity to various network destinations using `ping`.

#### Ping Local Gateway:
```bash
ping [your-gateway-ip]
# Example: ping 192.168.1.1
```

#### Ping External Host (Google DNS):
```bash
ping 8.8.8.8
```

---

### Step 4: Trace Network Path
Discover the path packets take to reach a destination.

#### Windows:
```cmd
tracert google.com
```

#### macOS/Linux:
```bash
traceroute google.com
```

---

## 🛠️ Troubleshooting

> [!WARNING]
> **"Request Timed Out" or "Destination Host Unreachable"?**
> 1. **Check your connection**: Are you actually connected to Wi-Fi or Ethernet?
> 2. **Firewalls**: Some networks block ICMP (Ping) traffic. Try pinging a different address like `1.1.1.1`.
> 3. **Admin Rights**: On some Linux systems, you may need `sudo` for certain network commands.

---

## 📊 Lab Results Template

Fill out this template with your findings:

```text
=== NETWORK DISCOVERY LAB RESULTS ===

- Interface Name: ________________
- IP Address: ___________________
- Default Gateway: ______________
- Total ARP neighbors: __________
- Google Ping Time: _____________
- Max Hops to Google: ___________
```

## 🎓 Learning Outcomes
After completing this lab, you should understand:
- How to identify your network configuration.
- How to discover other devices on your network.
- Basic network troubleshooting using `ping` and `tracert`.

---

**Next Lab:** [Lab 02: Identifying Network Components](./lab02-identify-components.md)