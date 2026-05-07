# Routing Fundamentals

> [!IMPORTANT]
> Routing is the process of moving packets across different networks. While a switch connects devices *inside* a network, a router connects the networks themselves.

## What is Routing?

At its core, routing is about making a decision: **"Where do I send this packet next?"**

- **Layer 3**: Routing operates at the Network Layer of the OSI model.
- **The Router**: A specialized device (or a MikroTik router) that maintains a "map" of the network called a **Routing Table**.

---

## 🛠️ The Routing Process

When a packet arrives at a MikroTik router, it follows a strict logical path:

1. **Check Destination IP**: The router looks at the destination address in the packet header.
2. **Consult Routing Table**: It looks for the best match for that address.
3. **Determine Next Hop**: It identifies which interface and which "next" router (gateway) should receive the packet.
4. **Encapsulate & Forward**: It re-wraps the packet into a new Layer 2 frame and sends it out.

---

## 💡 Routing vs. Switching

| Feature | Switching (L2) | Routing (L3) |
| :--- | :--- | :--- |
| **Identifier** | MAC Address | IP Address |
| **Table** | Host (MAC) Table | Routing Table |
| **Logic** | Learns from traffic | Configured manually or via protocols |
| **Broadcast** | Floods broadcasts | Blocks broadcasts |

---

## The Gateway of Last Resort

> [!TIP]
> A **Default Route** (`0.0.0.0/0`) is a catch-all rule. If the router doesn't have a specific path for a destination, it sends it to the default gateway (usually your ISP). Without this, you cannot access the Internet.

---

## ⚠️ Connectivity Check
In MikroTik, a route is only active if the **Next Hop** is reachable. 
- **Check-Gateway**: A feature in RouterOS that pings the gateway to ensure it's alive before using the route.

---

**Next:** [Static Routing Configuration](./static-routing.md)