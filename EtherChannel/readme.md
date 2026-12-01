# Lab 04: EtherChannel

## Objective
Bundle multiple physical links between switches into a single logical link (Port-channel) using LACP. This increases bandwidth and gives redundancy without Spanning Tree blocking the extra links. Verify the bundles and end-to-end connectivity.

## Topology
![Topology](etherchannel.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Switch0 | 2960-24TT | Access switch for PC0 |
| Switch1 | 2960-24TT | Central switch, two EtherChannels |
| Switch2 | 2960-24TT | Access switch for PC2 |
| PC0 – PC2 | PC-PT | End hosts |

## Links and Port-Channels
| Port-Channel | Between | Member Ports (both sides) | Protocol |
|--------------|---------|---------------------------|----------|
| Po1 | Switch0 ↔ Switch1 | Fa0/2 – Fa0/4 | LACP |
| Po2 | Switch1 ↔ Switch2 | Fa0/6 – Fa0/9 | LACP |

| Host | Connected To | Port |
|------|--------------|------|
| PC0 | Switch0 | Fa0/1 |
| PC1 | Switch1 | Fa0/1 |
| PC2 | Switch2 | Fa0/1 |

## IP Addressing
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| PC0 | Fa0 | 1.0.0.1 | 255.0.0.0 |
| PC1 | Fa0 | 1.0.0.2 | 255.0.0.0 |
| PC2 | Fa0 | 1.0.0.3 | 255.0.0.0 |

## Configuration

### Switch0
```
Switch(config)# hostname Switch0
Switch0(config)# interface range fa0/2 - 4
Switch0(config-if-range)# channel-group 1 mode active
Switch0(config-if-range)# exit
Switch0(config)# interface port-channel 1
Switch0(config-if)# switchport mode trunk
```

### Switch1
```
Switch(config)# hostname Switch1

! Bundle to Switch0
Switch1(config)# interface range fa0/2 - 4
Switch1(config-if-range)# channel-group 1 mode active
Switch1(config-if-range)# exit
Switch1(config)# interface port-channel 1
Switch1(config-if)# switchport mode trunk

! Bundle to Switch2
Switch1(config)# interface range fa0/6 - 9
Switch1(config-if-range)# channel-group 2 mode active
Switch1(config-if-range)# exit
Switch1(config)# interface port-channel 2
Switch1(config-if)# switchport mode trunk
```

### Switch2
```
Switch(config)# hostname Switch2
Switch2(config)# interface range fa0/6 - 9
Switch2(config-if-range)# channel-group 2 mode active
Switch2(config-if-range)# exit
Switch2(config)# interface port-channel 2
Switch2(config-if)# switchport mode trunk
```

## Verification
On each switch:
```
show etherchannel summary
show etherchannel port-channel
show interfaces trunk
show spanning-tree
```

From PC0 Command Prompt:
```
ping 1.0.0.2
ping 1.0.0.3
```

Expected result:
- `show etherchannel summary` shows the port-channels as `SU` (Layer 2, in use) and the member ports as `P` (bundled).
- Spanning Tree treats each bundle as one link, so none of the member ports are blocked.
- All pings between PCs succeed.

## Key Takeaways
- EtherChannel combines several physical links into one logical link, which adds bandwidth and redundancy.
- Without it, Spanning Tree would block all but one of the parallel links.
- **LACP** (IEEE 802.3ad) is the open standard, with modes `active` and `passive`. **PAgP** is Cisco proprietary, with modes `desirable` and `auto`. Setting `on` forces a bundle with no negotiation.
- Both ends need matching settings (speed, duplex, VLAN or trunk mode) or the bundle won't form.
- Configure the port-channel interface, not the individual member ports, once the bundle exists.
- If one member link fails, traffic continues over the remaining links.

## Files
- [etherchannel.pkt](etherchannel.pkt): open with Cisco Packet Tracer