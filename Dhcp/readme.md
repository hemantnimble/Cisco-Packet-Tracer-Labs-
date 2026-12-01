# Lab 06: DHCP

## Objective
Configure a Cisco router as a DHCP server so that PCs automatically receive an IP address, subnet mask, default gateway, and DNS server. Verify the leases on the router and on the clients.

## Topology
![Topology](topology.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Router0 | 2911 | DHCP server and default gateway |
| Switch0 | 2960 | Layer 2 switch |
| PC0 – PC6 | PC-PT | DHCP clients |

## Connections
| From | To |
|------|----|
| Router0 Gig0/2 | Switch0 Fa0/1 |
| Switch0 Fa0/2 – Fa0/8 | PC0 – PC6 (Fa0) |

## Addressing
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| Router0 | Gig0/2 | 222.222.222.222 | 255.255.255.0 |
| PC0 – PC6 | Fa0 | DHCP | 255.255.255.0 |

### DHCP Pool
| Setting | Value |
|---------|-------|
| Pool name | LAN |
| Network | 222.222.222.0 / 255.255.255.0 |
| Default gateway | 222.222.222.222 |
| DNS server | 222.222.222.222 |
| Excluded address | 222.222.222.222 |

## Configuration

### Router0
```
Router(config)# hostname Router0
Router0(config)# interface gig0/2
Router0(config-if)# ip address 222.222.222.222 255.255.255.0
Router0(config-if)# no shutdown
Router0(config-if)# exit

Router0(config)# ip dhcp excluded-address 222.222.222.222
Router0(config)# ip dhcp pool LAN
Router0(dhcp-config)# network 222.222.222.0 255.255.255.0
Router0(dhcp-config)# default-router 222.222.222.222
Router0(dhcp-config)# dns-server 222.222.222.222
```

### Switch0
No configuration is needed. All ports are in VLAN 1 by default.

### PCs
On each PC: `Desktop → IP Configuration → DHCP`.

## Verification

On Router0:
```
show ip dhcp binding
show ip dhcp pool
show ip dhcp server statistics
show running-config | section dhcp
```

On a PC (Command Prompt):
```
ipconfig /all
ping 222.222.222.222
ping 222.222.222.3
```

Expected result:
- Each PC receives an address from `222.222.222.0/24`. PC6 received `222.222.222.3`.
- The gateway and DNS server on each PC show `222.222.222.222`.
- `show ip dhcp binding` lists each PC's leased address with its MAC address.
- Pings between PCs and to the router succeed.

## Key Takeaways
- DHCP automatically assigns IP address, mask, gateway, and DNS to clients, which avoids manual configuration errors.
- The DHCP exchange is **DORA**: Discover, Offer, Request, Acknowledge.
- `ip dhcp excluded-address` keeps addresses (like the router's own IP or servers) out of the pool. Configure it before the pool so those addresses are never leased.
- `default-router` and `dns-server` in the pool are what the clients receive as gateway and DNS.
- When the DHCP server is on the same subnet as the clients, no relay is needed. For a different subnet, `ip helper-address` on the router interface is required.
- Leases are temporary and time out after the configured lease duration.

## Files
- [dhcp.pkt](dhcp.pkt): open with Cisco Packet Tracer