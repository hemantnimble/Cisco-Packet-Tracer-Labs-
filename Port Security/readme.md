# Lab 05: Port Security

## Objective
Secure switch access ports so that only specific, known devices can connect. Bind each port to the MAC address of its PC, then test what happens when an unauthorized device is connected (port violation).

## Topology
![Topology](topology.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Switch0 | 2960-24TT | Access switch with port security |
| PC0 – PC2 | PC-PT | End hosts |

## Port and MAC Mapping
| Host | Switch Port | MAC Address | IP Address | Subnet Mask |
|------|-------------|-------------|------------|-------------|
| PC0 | Fa0/3 | 0001.C7C9.3483 | 192.168.1.1 | 255.255.255.0 |
| PC1 | Fa0/2 | 0001.9775.6CB3 | 192.168.1.2 | 255.255.255.0 |
| PC2 | Fa0/1 | 000C.CF7A.95E7 | 192.168.1.3 | 255.255.255.0 |

## Configuration

### Switch0
```
Switch(config)# hostname Switch0

! Fa0/1 - PC2
Switch0(config)# interface fa0/1
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport port-security
Switch0(config-if)# switchport port-security maximum 1
Switch0(config-if)# switchport port-security mac-address 000C.CF7A.95E7
Switch0(config-if)# switchport port-security violation shutdown

! Fa0/2 - PC1
Switch0(config)# interface fa0/2
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport port-security
Switch0(config-if)# switchport port-security maximum 1
Switch0(config-if)# switchport port-security mac-address 0001.9775.6CB3
Switch0(config-if)# switchport port-security violation shutdown

! Fa0/3 - PC0
Switch0(config)# interface fa0/3
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport port-security
Switch0(config-if)# switchport port-security maximum 1
Switch0(config-if)# switchport port-security mac-address 0001.C7C9.3483
Switch0(config-if)# switchport port-security violation shutdown
```

## Verification
```
show port-security
show port-security interface fa0/1
show port-security address
show interfaces status
show running-config
```

From PC0:
```
ping 192.168.1.2
ping 192.168.1.3
```

### Testing a Violation
1. Disconnect PC2 from Fa0/1 and connect a different PC (different MAC) to that port.
2. The port goes into the **err-disabled** state and the link light turns red.
3. Confirm with `show interfaces status` and `show port-security interface fa0/1`.
4. Reconnect the original PC and recover the port:
```
Switch0(config)# interface fa0/1
Switch0(config-if)# shutdown
Switch0(config-if)# no shutdown
```

Expected result:
- Pings between the three authorized PCs succeed.
- An unauthorized MAC causes a violation and shuts the port down.
- `show port-security` shows the violation count and the secure MAC address for each port.

## Key Takeaways
- Port security limits which devices can use a switch port, based on MAC address.
- It only works on **access** ports (or trunks configured manually), not on dynamic ports.
- MAC addresses can be **static** (`mac-address`), **dynamic**, or **sticky** (learned automatically and saved to the running config).
- Violation modes:
  - `protect`: drops unauthorized frames silently.
  - `restrict`: drops frames and sends a log or SNMP alert.
  - `shutdown` (default): puts the port in err-disabled state.
- An err-disabled port is recovered with `shutdown` then `no shutdown`.
- Port security helps against MAC flooding and unauthorized devices being plugged in.

## Files
- [port-security.pkt](port-security.pkt): open with Cisco Packet Tracer