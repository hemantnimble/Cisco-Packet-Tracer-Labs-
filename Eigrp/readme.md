# Lab 02: EIGRP Routing

## Objective
Configure EIGRP on a ring of five routers so that PC0 and PC1 can reach each other. Verify neighbor adjacencies, learned routes, and end-to-end connectivity.

## Topology
![Topology](eigrp.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Router0 – Router4 | Router-PT | EIGRP routers (AS 100) |
| PC0 | PC-PT | Host on 1.0.0.0 network |
| PC1 | PC-PT | Host on 7.0.0.0 network |

## IP Addressing

| Device | Interface | IP Address | Subnet Mask | Notes |
|--------|-----------|------------|-------------|-------|
| Router3 | Fa0/0 | 1.0.0.1 | 255.0.0.0 | LAN, PC0 gateway |
| Router3 | Se2/0 | 2.0.0.1 | 255.0.0.0 | DCE, link to Router0 |
| Router3 | Se3/0 | 3.0.0.1 | 255.0.0.0 | Link to Router4 |
| Router0 | Se2/0 | 2.0.0.2 | 255.0.0.0 | Link to Router3 |
| Router0 | Se3/0 | 4.0.0.1 | 255.0.0.0 | DCE, link to Router1 |
| Router1 | Se2/0 | 4.0.0.2 | 255.0.0.0 | Link to Router0 |
| Router1 | Se3/0 | 6.0.0.1 | 255.0.0.0 | DCE, link to Router2 |
| Router2 | Se2/0 | 6.0.0.2 | 255.0.0.0 | Link to Router1 |
| Router2 | Se3/0 | 5.0.0.2 | 255.0.0.0 | DCE, link to Router4 |
| Router2 | Fa0/0 | 7.0.0.1 | 255.0.0.0 | LAN, PC1 gateway |
| Router4 | Se3/0 | 3.0.0.2 | 255.0.0.0 | DCE, link to Router3 |
| Router4 | Se2/0 | 5.0.0.1 | 255.0.0.0 | Link to Router2 |
| PC0 | Fa0 | 1.0.0.2 | 255.0.0.0 | Gateway: 1.0.0.1 |
| PC1 | Fa0 | 7.0.0.2 | 255.0.0.0 | Gateway: 7.0.0.1 |

## Networks
| Network | Link |
|---------|------|
| 1.0.0.0 | PC0 ↔ Router3 |
| 2.0.0.0 | Router3 ↔ Router0 |
| 3.0.0.0 | Router3 ↔ Router4 |
| 4.0.0.0 | Router0 ↔ Router1 |
| 5.0.0.0 | Router4 ↔ Router2 |
| 6.0.0.0 | Router1 ↔ Router2 |
| 7.0.0.0 | Router2 ↔ PC1 |

## Configuration

### Router3
```
Router(config)# hostname Router3
Router3(config)# interface fa0/0
Router3(config-if)# ip address 1.0.0.1 255.0.0.0
Router3(config-if)# no shutdown
Router3(config)# interface se2/0
Router3(config-if)# ip address 2.0.0.1 255.0.0.0
Router3(config-if)# clock rate 64000
Router3(config-if)# no shutdown
Router3(config)# interface se3/0
Router3(config-if)# ip address 3.0.0.1 255.0.0.0
Router3(config-if)# no shutdown
Router3(config)# router eigrp 100
Router3(config-router)# network 1.0.0.0
Router3(config-router)# network 2.0.0.0
Router3(config-router)# network 3.0.0.0
Router3(config-router)# no auto-summary
```

### Router0
```
Router(config)# hostname Router0
Router0(config)# interface se2/0
Router0(config-if)# ip address 2.0.0.2 255.0.0.0
Router0(config-if)# no shutdown
Router0(config)# interface se3/0
Router0(config-if)# ip address 4.0.0.1 255.0.0.0
Router0(config-if)# clock rate 64000
Router0(config-if)# no shutdown
Router0(config)# router eigrp 100
Router0(config-router)# network 2.0.0.0
Router0(config-router)# network 4.0.0.0
Router0(config-router)# no auto-summary
```

### Router1
```
Router(config)# hostname Router1
Router1(config)# interface se2/0
Router1(config-if)# ip address 4.0.0.2 255.0.0.0
Router1(config-if)# no shutdown
Router1(config)# interface se3/0
Router1(config-if)# ip address 6.0.0.1 255.0.0.0
Router1(config-if)# clock rate 64000
Router1(config-if)# no shutdown
Router1(config)# router eigrp 100
Router1(config-router)# network 4.0.0.0
Router1(config-router)# network 6.0.0.0
Router1(config-router)# no auto-summary
```

### Router2
```
Router(config)# hostname Router2
Router2(config)# interface fa0/0
Router2(config-if)# ip address 7.0.0.1 255.0.0.0
Router2(config-if)# no shutdown
Router2(config)# interface se2/0
Router2(config-if)# ip address 6.0.0.2 255.0.0.0
Router2(config-if)# no shutdown
Router2(config)# interface se3/0
Router2(config-if)# ip address 5.0.0.2 255.0.0.0
Router2(config-if)# clock rate 64000
Router2(config-if)# no shutdown
Router2(config)# router eigrp 100
Router2(config-router)# network 5.0.0.0
Router2(config-router)# network 6.0.0.0
Router2(config-router)# network 7.0.0.0
Router2(config-router)# no auto-summary
```

### Router4
```
Router(config)# hostname Router4
Router4(config)# interface se3/0
Router4(config-if)# ip address 3.0.0.2 255.0.0.0
Router4(config-if)# clock rate 64000
Router4(config-if)# no shutdown
Router4(config)# interface se2/0
Router4(config-if)# ip address 5.0.0.1 255.0.0.0
Router4(config-if)# no shutdown
Router4(config)# router eigrp 100
Router4(config-router)# network 3.0.0.0
Router4(config-router)# network 5.0.0.0
Router4(config-router)# no auto-summary
```

## Verification
On any router:
```
show ip eigrp neighbors
show ip route
show ip route eigrp
show ip protocols
show ip eigrp topology
```

From PC0 Command Prompt:
```
ping 7.0.0.2
tracert 7.0.0.2
```

Expected result:
- Each router shows its directly connected EIGRP neighbors.
- Routes to all seven networks appear in the routing table marked with `D` (EIGRP).
- Ping from PC0 to PC1 succeeds.
- The traceroute shows the path chosen by EIGRP, via Router4 or via Router0 and Router1.

## Key Takeaways
- EIGRP is an advanced distance-vector protocol that forms neighbor adjacencies and shares routing updates automatically.
- The `network` command tells EIGRP which interfaces to run on and advertise.
- All routers in the same EIGRP domain must use the same AS number.
- `no auto-summary` stops EIGRP from summarizing at classful boundaries.
- The ring topology gives redundancy: if one path fails, EIGRP converges to the other.
- DCE serial interfaces need a `clock rate`.

## Files
- [eigrp.pkt](eigrp.pkt): open with Cisco Packet Tracer