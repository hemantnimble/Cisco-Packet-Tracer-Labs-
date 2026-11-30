# Lab 01: Basic LAN Connectivity

## Objective
Compare how two PCs connect and communicate through different network devices: hub, repeater, bridge, switch, direct cable, and wireless access point. Verify connectivity in each setup with ping.

## Topology
![Topology](topology.png)

## Scenarios

| # | Connection Type | Devices | Cable Type |
|---|-----------------|---------|------------|
| 1 | Hub | PC0 ↔ Hub0 ↔ PC1 | Copper straight-through |
| 2 | Repeater | PC2 ↔ Repeater0 ↔ PC3 | Copper straight-through |
| 3 | Bridge | PC9 ↔ Bridge0 ↔ PC10 | Copper straight-through |
| 4 | Switch | PC4 ↔ Switch0 (2960-24TT) ↔ PC5 | Copper straight-through |
| 5 | Direct (no device) | PC7 ↔ PC8 | Copper crossover |
| 6 | Wireless | PC11 ↔ AccessPoint4 ↔ PC12 | Wireless |

## IP Addressing

| Scenario | Device | Interface | IP Address | Subnet Mask |
|----------|--------|-----------|------------|-------------|
| Hub | PC0 | Fa0 | 10.1.1.1 | 255.0.0.0 |
| Hub | PC1 | Fa0 | 10.1.1.2 | 255.0.0.0 |
| Repeater | PC2 | Fa0 | 20.1.1.1 | 255.0.0.0 |
| Repeater | PC3 | Fa0 | 20.1.1.2 | 255.0.0.0 |
| Switch | PC4 | Fa0 | 30.1.1.1 | 255.0.0.0 |
| Switch | PC5 | Fa0 | 30.1.1.2 | 255.0.0.0 |
| Direct | PC7 | Fa0 | 40.1.1.1 | 255.0.0.0 |
| Direct | PC8 | Fa0 | 40.1.1.2 | 255.0.0.0 |
| Bridge | PC9 | Fa0 | 50.1.1.1 | 255.0.0.0 |
| Bridge | PC10 | Fa0 | 50.1.1.2 | 255.0.0.0 |
| Wireless | PC11 | Wireless | 60.1.1.2 | 255.0.0.0 |
| Wireless | PC12 | Wireless | 60.1.1.3 | 255.0.0.0 |

## Port Connections

| Scenario | Connection |
|----------|------------|
| Hub | PC0 Fa0 ↔ Hub0 Fa0, Hub0 Fa1 ↔ PC1 Fa0 |
| Repeater | PC2 Fa0 ↔ Repeater0 Eth0, Repeater0 Eth1 ↔ PC3 Fa0 |
| Bridge | PC9 Fa0 ↔ Bridge0 Eth0/1, Bridge0 Eth1/1 ↔ PC10 Fa0 |
| Switch | PC4 Fa0 ↔ Switch0 Fa0/1, Switch0 Fa0/2 ↔ PC5 Fa0 |
| Direct | PC7 Fa0 ↔ PC8 Fa0 |

## Configuration
Only static IP addresses were configured on the PCs:

`Desktop → IP Configuration → Static`, then enter the IP address and subnet mask.

For the wireless pair, the PC's wired module was replaced with a wireless NIC so it could associate with the access point.

## Verification
From the Command Prompt of the first PC in each pair:

```
ping 10.1.1.2
ping 20.1.1.2
ping 30.1.1.2
ping 40.1.1.2
ping 50.1.1.2
ping 60.1.1.3
```

All pings should succeed, confirming Layer 1/2 connectivity in each scenario.

## Key Takeaways
- **Hub:** Broadcasts every frame to all ports (one collision domain).
- **Repeater:** Regenerates and amplifies the signal and extends the cable distance.
- **Bridge:** Connects two segments and filters traffic using MAC addresses.
- **Switch:** Forwards frames only to the correct port using a MAC address table.
- **Crossover cable:** Lets two like devices (PC to PC) connect directly.
- **Access point:** Provides wireless connectivity to the LAN.

## Files
- [basic-lan-connectivity.pkt](basic-lan-connectivity.pkt): open with Cisco Packet Tracer