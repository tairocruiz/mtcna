# QUIC Protocol Deep Dive

> [!NOTE]
> **QUIC (Quick UDP Internet Connections)** is the foundation of **HTTP/3**. For MikroTik administrators, understanding QUIC is vital because it moves web traffic from TCP/443 to UDP/443, which can bypass traditional Layer 7 filters if not handled correctly.

## What is QUIC?

QUIC is a modern transport layer protocol designed by Google and later standardized by the IETF. It improves web performance by reducing connection latency and providing better resilience in mobile environments.

## QUIC vs TCP

| Feature | TCP | QUIC |
| :--- | :--- | :--- |
| **Connection Setup** | 3-way handshake (1-3 RTT) | 0-RTT or 1-RTT |
| **Multiplexing** | Single stream per connection | Multiple streams |
| **Encryption** | Separate (TLS) | Built-in (TLS 1.3) |
| **Connection Migration** | No | Yes |
| **Head-of-Line Blocking** | Yes | No (per stream) |

---

## 🛠️ MikroTik Configuration for QUIC

Because QUIC uses UDP, traditional TCP-based firewall rules won't see it.

### 1. Firewall Rules
To allow or block QUIC, you must target **UDP port 443**.
```routeros
# Allow QUIC traffic
/ip firewall filter
add chain=forward protocol=udp dst-port=443 action=accept comment="Allow HTTP/3 (QUIC)"
```

### 2. FastTrack Considerations
QUIC traffic can be FastTracked just like TCP, which is recommended for performance on home/SOHO routers.

---

## Why QUIC Matters for MTCNA
- **Reliability**: Connection Migration allows a user to switch from Wi-Fi to LTE without dropping their session.
- **Speed**: 0-RTT means the first data packet can be sent alongside the first handshake packet.
- **Security**: Unlike TCP, QUIC is encrypted from the very first packet.

---

## Summary
QUIC represents a significant evolution in transport protocols:
- **Performance**: Faster connections and better throughput.
- **Reliability**: Connection migration and error recovery.
- **Security**: Built-in encryption and security features.

**Next:** [Data Encapsulation Process](./data-encapsulation.md)