# Cisco Packet Tracer - RIP Routing

## 📌 Project Overview

This project demonstrates the configuration of **RIP (Routing Information Protocol)** using Cisco Packet Tracer.

The network consists of three routers connected through different networks, with multiple LANs containing switches and PCs.

The main objective is to configure RIP routing so that all devices in the different networks can communicate with each other.

## 🌐 Network Topology

The topology contains:

- 3 Cisco Routers
- 4 Cisco Switches
- Multiple PCs
- Router-to-Router connections
- Multiple LAN networks
- RIP routing configuration

### Routers

- Router0
- Router1
- Router2

### Networks

| Network | Purpose |
|---|---|
| 10.0.0.0 | Router0 LAN |
| 172.16.0.0 | Router0 LAN |
| 2.0.0.0 | Router0 ↔ Router1 |
| 3.0.0.0 | Router1 ↔ Router2 |
| 192.168.0.0 | Router1 LAN |
| 192.168.1.0 | Router2 LAN |
| 4.0.0.0 | Router0 ↔ Router2 |

## 🔢 IP Addressing

### Router0

- `10.0.0.1`
- `172.16.0.1`
- `2.0.0.1`
- `4.0.0.1`

### Router1

- `2.0.0.2`
- `3.0.0.1`
- `192.168.0.1`

### Router2

- `3.0.0.2`
- `4.0.0.2`
- `192.168.1.1`

## ⚙️ Routing Configuration

RIP is configured on the routers to dynamically exchange routing information between different networks.

The RIP configuration is performed using Cisco IOS commands such as:

```bash
router rip
version 2
network <network-address>
```

RIP allows routers to automatically learn remote networks and update their routing tables.

After configuring RIP, the routing table can be checked using:

```bash
show ip route
```

RIP routes are identified by:

```text
R
```

## 🧪 Connectivity Testing

After configuring RIP, connectivity can be tested using:

```bash
ping <destination-ip>
```

Successful ping results confirm that devices in different networks can communicate through the routers.

## 🎯 Project Objectives

This project was created to practice:

- IPv4 addressing
- Network topology design
- Router configuration
- Dynamic routing
- RIP configuration
- RIP Version 2
- Routing table analysis
- Network connectivity testing
- Basic troubleshooting

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS
- IPv4
- RIP Version 2

## 📁 Project File

The complete Packet Tracer project is available in:

```text
RIP.pkt
```

Open the `.pkt` file using Cisco Packet Tracer to view the complete topology and configurations.

