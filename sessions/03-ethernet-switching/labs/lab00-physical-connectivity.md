# Lab 00: Physical Connectivity and Auto-MDIX

> [!NOTE]
> Before any routing or switching can happen, the physical link must be "Up". In this lab, we explore the hardware logic that makes modern cabling simple.

## 🎯 Lab Objectives
By the end of this lab, you will be able to:
- **Identify** the difference between Straight-through and Crossover cables.
- **Verify** the physical link status (Running) in RouterOS.
- **Understand** how Auto-MDIX resolves cable mismatches automatically.

---

> [!TIP]
> **🔬 Theory Proof: Address Resolution (ARP)**
> Open Wireshark during this lab. You will see a broadcast packet (`Who has 10.0.0.1? Tell 10.0.0.2`). This proves how the **Data Link Layer** (MAC) finds the **Network Layer** (IP) partner.

## 🛠️ Equipment Needed
- Two MikroTik Routers (any model with Ethernet ports).
- One Straight-through Ethernet cable (Standard UTP).
- One Crossover Ethernet cable (if available, for comparison).

---

## 📝 Lab Steps

### Step 1: Connecting Two Similar Devices
1. Take a **Straight-through** cable.
2. Connect `ether1` of Router A to `ether1` of Router B.
3. Observe the LEDs on both ports.

### Step 2: Verifying the Link in RouterOS
1. Log into Router A via Winbox or WebFig.
2. Go to **Interfaces**.
3. Look at `ether1`. 
4. **Question**: Does it show an **"R"** (Running) flag next to it?

### Step 3: The Auto-MDIX Proof
Modern MikroTik devices use **Auto-MDIX**. 
1. Go to `Interfaces` -> `Ethernet` -> `ether1`.
2. Ensure **Auto-Negotiation** is checked.
3. Notice that even though you used a "Straight-through" cable (which normally only connects a Router to a Switch), the link is **Up**.
4. **Explanation**: The router's switch chip automatically "crossed" the wires internally to allow the two routers to talk.

---

## 🔍 Verification Commands
```routeros
# Check if the interface is 'running' (physical link is up)
/interface ethernet print where name=ether1
```
*Expected Output: Look for the `R` flag in the first column.*

---

## ❓ Lab Questions
1. Why did we traditionally need crossover cables for router-to-router connections?
2. What setting must be enabled for Auto-MDIX to function correctly?
3. If the LED on the port is OFF, what are the three most likely physical causes?

---

**Next Lab:** [Lab 01: Switch Configuration](./lab01-switch-config.md)
