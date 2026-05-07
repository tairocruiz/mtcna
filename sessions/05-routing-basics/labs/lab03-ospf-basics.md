# Lab 03: Basic OSPF Configuration (Introduction)

> [!NOTE]
> While static routing is great for small networks, **OSPF (Open Shortest Path First)** is used to automate the routing table in larger environments. In this lab, we will see how routers "talk" to each other to share networks.

## 🎯 Lab Objectives
By the end of this lab, you will be able to:
- **Enable** the OSPF instance in RouterOS.
- **Configure** OSPF Areas and Interfaces.
- **Verify** OSPF Neighbors and dynamic routing table entries.

---

## 🏗️ Lab Topology

```mermaid
graph LR
    R1[Router 1] --- R2[Router 2]
    R2 --- R3[Router 3]
```

### IP Schema
- **R1-R2 Link**: 10.0.12.0/30
- **R2-R3 Link**: 10.0.23.0/30
- **R1 LAN**: 192.168.10.0/24
- **R3 LAN**: 192.168.30.0/24

---

## 📝 Lab Steps

### Step 1: Basic IP Setup
Assign the IPs to the interfaces on all three routers. Ensure you can ping your direct neighbors.

### Step 2: Configure OSPF Instance
On all routers, we use the default OSPF instance.
```routeros
/routing ospf instance
add name=default-v2 version=2 router-id=1.1.1.1
```
*(Change `router-id` to `2.2.2.2` and `3.3.3.3` on R2 and R3 respectively).*

### Step 3: Configure OSPF Area
We will use the standard Backbone area (Area 0).
```routeros
/routing ospf area
add name=backbone-area instance=default-v2 area-id=0.0.0.0
```

### Step 4: Add Interfaces/Templates
In RouterOS v7, we add interfaces to the area using Templates.
```routeros
/routing ospf interface-template
add area=backbone-area interfaces=ether1 networks=10.0.12.0/30 type=ptp
add area=backbone-area interfaces=ether2 networks=192.168.10.0/24 type=broadcast
```

---

## 🔍 Verification

### 1. Check Neighbors
Do you see the other routers?
```routeros
/routing ospf neighbor print
```
*Status should be `Full`.*

### 2. Check the Routing Table
Do you see the LANs of the other routers?
```routeros
/ip route print
```
*Look for the `ADo` flag (Active, Dynamic, OSPF).*

---

## ❓ Lab Questions
1. What happens to the routing table if you unplug the link between R1 and R2?
2. Why do we set the link type to `ptp` (Point-to-Point) for the router-to-router links?

---

**Back to Session:** [Session 05 README](../README.md)
