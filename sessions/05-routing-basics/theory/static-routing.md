# Static Routing Configuration

> [!IMPORTANT]
> Static routing is the manual entry of paths into the routing table. It is precise, simple, and requires very little CPU overhead, making it ideal for small networks and fixed connections.

## How to Configure a Static Route

To create a static route, you need three pieces of information:
1. **Dst. Address**: The network you want to reach.
2. **Gateway**: The IP of the next router or the local interface to exit from.
3. **Distance**: The "priority" of the route.

---

## 🛠️ MikroTik Context: The `/ip route` Command

In RouterOS, static routes are the most common way to manage traffic.
```routeros
/ip route
add dst-address=10.0.0.0/24 gateway=192.168.1.1 distance=1
```

### Administrative Distance (AD)
If you have multiple paths to the same destination, the router uses AD to choose the "best" one. **Lower is better!**

| Source | Default AD |
| :--- | :--- |
| **Connected** | 0 |
| **Static Route** | 1 |
| **eBGP** | 20 |
| **OSPF** | 110 |
| **RIP** | 120 |

---

## 💡 Types of Static Routes

- **Default Route (`0.0.0.0/0`)**: The exit path for all unknown traffic (The Internet).
- **Floating Static Route**: A backup route with a higher AD (e.g., distance=10) that only becomes active if the primary route fails.
- **Blackhole Route**: A route that intentionally drops traffic (`type=blackhole`).

---

## ⚠️ Common Pitfalls
- **Recursive Routing**: Ensuring the gateway you specify is itself reachable.
- **Routing Loops**: When two routers point to each other for the same destination.

---

**Next:** [Dynamic Routing Protocols](./dynamic-routing.md)