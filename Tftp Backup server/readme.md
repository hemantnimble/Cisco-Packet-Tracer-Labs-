# Lab 07: TFTP Backup Server

## Objective
Use a TFTP server to back up a router's running configuration, and restore it when needed. Verify that the backup file appears on the server and that the router can copy it back.

## Topology
![Topology](tftp.png)

## Devices
| Device | Model | Role |
|--------|-------|------|
| Router0 | 2901 | Device being backed up |
| Server0 | Server-PT | TFTP server |

## Connections
| From | To | Cable |
|------|----|-------|
| Router0 Gig0/0 | Server0 Fa0 | Copper crossover |

## IP Addressing
| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| Router0 | Gig0/0 | 192.168.1.1 | 255.255.255.0 |
| Server0 | Fa0 | 192.168.1.2 | 255.255.255.0 |

## Configuration

### Server0
1. `Desktop → IP Configuration`: set the static IP address and mask from the table above.
2. `Services → TFTP`: set the service to **On**.

### Router0
```
Router(config)# interface gig0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# end
```

### Back Up the Config to the Server
```
Router# ping 192.168.1.2
Router# copy running-config tftp
Address or name of remote host []? 192.168.1.2
Destination filename [Router-confg]?
```
Press Enter to accept the default file name. Save the startup config first if you also want it backed up:
```
Router# write memory
Router# copy startup-config tftp
```

### Restore the Config from the Server
```
Router# copy tftp running-config
Address or name of remote host []? 192.168.1.2
Source filename []? Router-confg
Destination filename [running-config]?
```

## Verification
On Router0:
```
ping 192.168.1.2
show running-config
```

On Server0:
`Services → TFTP` and check that `Router-confg` is in the file list.

Expected result:
- The ping to the server succeeds.
- The copy command ends with a message showing the bytes transferred and no errors (`!!!` while transferring).
- `Router-confg` appears in the server's TFTP file list.
- After a restore, the router shows the saved configuration.

## Key Takeaways
- **TFTP** (Trivial File Transfer Protocol) is a simple, connectionless file transfer protocol that uses UDP port 69.
- It has no authentication or encryption, so use it only on trusted networks. For secure transfers, use SCP or SFTP in real environments.
- Regular config backups let you recover quickly after a device failure or a bad change.
- The router must have IP connectivity to the server before copying, so always test with `ping` first.
- `copy running-config tftp` backs up the current config. `copy tftp running-config` restores it and merges it with the existing config, rather than replacing it.
- The same method also backs up and upgrades IOS images (`copy flash tftp` and `copy tftp flash`).

## Files
- [tftp-backup-server.pkt](tftp-backup-server.pkt): open with Cisco Packet Tracer