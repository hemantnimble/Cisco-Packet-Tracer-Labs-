# Lab 03: Inter-VLAN Routing

## Objective
Configure VLANs and enable communication between them using two methods:
1. **Router-on-a-stick**: one router interface with sub-interfaces.
2. **Layer 3 switch**: SVIs on a multilayer switch.

Verify that hosts in different VLANs can ping each other.

## Topology
![Topology](intervlan.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Router0 | Router-PT | Inter-VLAN router (router-on-a-stick) |
| Switch0 | 2960-24TT | Layer 2 switch, trunk to router |
| Multilayer Switch0 | 3560-24PS | Layer 3 switch with SVIs |
| PC0 – PC3 | PC-PT | Hosts for method 1 |
| PC5, PC6 | PC-PT | Hosts for method 2 |

## Part 1: Router-on-a-Stick

### VLANs and Ports
| VLAN | Name | Subnet | Switch Ports | Hosts |
|------|------|--------|--------------|-------|
| 10 | SALES | 192.168.10.0/24 | Fa0/1, Fa0/2 | PC0, PC2 |
| 20 | HR | 192.168.20.0/24 | Fa0/3, Fa0/4 | PC1, PC3 |
| Trunk | – | – | Fa0/24 | Router0 Gig0/1 |

### IP Addressing
| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| Router0 | Gig0/1.10 | 192.168.10.1 | 255.255.255.0 | – |
| Router0 | Gig0/1.20 | 192.168.20.1 | 255.255.255.0 | – |
| PC0 | Fa0 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC2 | Fa0 | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| PC1 | Fa0 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| PC3 | Fa0 | 192.168.20.3 | 255.255.255.0 | 192.168.20.1 |

### Switch0 Configuration
```
Switch(config)# hostname Switch0
Switch0(config)# vlan 10
Switch0(config-vlan)# name SALES
Switch0(config)# vlan 20
Switch0(config-vlan)# name HR

Switch0(config)# interface range fa0/1 - 2
Switch0(config-if-range)# switchport mode access
Switch0(config-if-range)# switchport access vlan 10

Switch0(config)# interface range fa0/3 - 4
Switch0(config-if-range)# switchport mode access
Switch0(config-if-range)# switchport access vlan 20

Switch0(config)# interface fa0/24
Switch0(config-if)# switchport mode trunk
```

### Router0 Configuration
```
Router(config)# hostname Router0
Router0(config)# interface gig0/1
Router0(config-if)# no shutdown

Router0(config)# interface gig0/1.10
Router0(config-subif)# encapsulation dot1q 10
Router0(config-subif)# ip address 192.168.10.1 255.255.255.0

Router0(config)# interface gig0/1.20
Router0(config-subif)# encapsulation dot1q 20
Router0(config-subif)# ip address 192.168.20.1 255.255.255.0
```

## Part 2: Layer 3 Switch (SVI)

### VLANs and Ports
| VLAN | Name | Network | Switch Port | Host |
|------|------|---------|-------------|------|
| 10 | VLAN10 | 1.0.0.0/8 | Fa0/1 | PC5 |
| 20 | VLAN20 | 2.0.0.0/8 | Fa0/2 | PC6 |

### IP Addressing
| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| Multilayer Switch0 | VLAN 10 (SVI) | 1.0.0.254 | 255.0.0.0 | – |
| Multilayer Switch0 | VLAN 20 (SVI) | 2.0.0.1 | 255.0.0.0 | – |
| PC5 | Fa0 | 1.0.0.1 | 255.0.0.0 | 1.0.0.254 |
| PC6 | Fa0 | 2.0.0.2 | 255.0.0.0 | 2.0.0.1 |

### Multilayer Switch0 Configuration
```
Switch(config)# hostname MLS0
MLS0(config)# ip routing

MLS0(config)# vlan 10
MLS0(config-vlan)# name VLAN10
MLS0(config)# vlan 20
MLS0(config-vlan)# name VLAN20

MLS0(config)# interface fa0/1
MLS0(config-if)# switchport mode access
MLS0(config-if)# switchport access vlan 10

MLS0(config)# interface fa0/2
MLS0(config-if)# switchport mode access
MLS0(config-if)# switchport access vlan 20

MLS0(config)# interface vlan 10
MLS0(config-if)# ip address 1.0.0.254 255.0.0.0
MLS0(config-if)# no shutdown

MLS0(config)# interface vlan 20
MLS0(config-if)# ip address 2.0.0.1 255.0.0.0
MLS0(config-if)# no shutdown
```

## Verification

**Router-on-a-stick**
```
Switch0# show vlan brief
Switch0# show interfaces trunk
Router0# show ip interface brief
Router0# show ip route
```
From PC0:
```
ping 192.168.10.3    (same VLAN)
ping 192.168.20.2    (different VLAN, through the router)
```

**Layer 3 switch**
```
MLS0# show vlan brief
MLS0# show ip interface brief
MLS0# show ip route
```
From PC5:
```
ping 2.0.0.2
```

Expected result: pings succeed both within a VLAN and between VLANs. Before routing is configured, inter-VLAN pings fail.

## Key Takeaways
- VLANs split a network into separate broadcast domains, so devices in different VLANs can't talk without a Layer 3 device.
- **Router-on-a-stick** uses one physical link (a trunk) with one sub-interface per VLAN. It's cheap but the single link can become a bottleneck.
- `encapsulation dot1q <vlan-id>` tags each sub-interface with its VLAN.
- A **Layer 3 switch** routes between VLANs using SVIs and `ip routing`, and is faster and more scalable.
- Each PC's default gateway must be the router sub-interface or SVI of its own VLAN.

## Files
- [inter-vlan.pkt](inter-vlan.pkt): open with Cisco Packet Tracer