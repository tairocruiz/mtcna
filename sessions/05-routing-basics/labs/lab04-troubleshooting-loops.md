# Lab 04: Troubleshooting Routing Loops

> [!CAUTION]
> A routing loop occurs when packets are passed around in a circle, never reaching their destination. This can saturate links and crash routers. In this lab, we will intentionally create and then fix a loop.

## 🎯 Lab Objectives
By the end of this lab, you will be able to:
- **Identify** a routing loop using `tool traceroute`.
- **Analyze** the TTL (Time to Live) expiration in packet captures.
- **Resolve** the loop by correcting static route priorities.

---

## 🏗️ Scenario
You have three routers in a triangle. 
- **Router A** thinks the way to `1.1.1.1` is via **Router B**.
- **Router B** thinks the way to `1.1.1.1` is via **Router C**.
- **Router C** thinks the way to `1.1.1.1` is via **Router A**.

---

## 📝 Lab Steps

### Step 1: Create the Loop
Manually add these routes:
- **R1**: `/ip route add dst-address=1.1.1.1/32 gateway=R2-IP`
- **R2**: `/ip route add dst-address=1.1.1.1/32 gateway=R3-IP`
- **R3**: `/ip route add dst-address=1.1.1.1/32 gateway=R1-IP`

### Step 2: Observe the "Storm"
From R1, try to ping `1.1.1.1`. 
```routeros
/ping 1.1.1.1
```
Observe the "TTL exceeded" or "timeout" messages.

### Step 3: Trace the Path
Use the traceroute tool to see exactly where the packet is going.
```routeros
/tool traceroute address=1.1.1.1
```
*You will see the packet bouncing between R1, R2, and R3 repeatedly.*

### Step 4: Fix the Loop
Identify which router *actually* has the link to `1.1.1.1` and correct the static routes to point towards it in a linear fashion.

---

## 💡 Discussion
- **What is TTL?** Every time a packet hits a router, its TTL decreases by 1. When it hits 0, the router drops it and sends an ICMP error. This prevents loops from lasting forever.
- **How did we fix it?** By ensuring that every "Next Hop" actually brings the packet closer to the destination, rather than further away.

---

**Back to Session:** [Session 05 README](../README.md)
