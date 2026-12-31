# Two LAN Networks Connected Using a Cisco Router

## Project Overview
This project demonstrates how to connect two separate Local Area Networks (LANs) using a Cisco router in Cisco Packet Tracer.

The objective was to configure IP addresses, subnet masks, default gateways and router interfaces to enable communication between devices in different networks.

## Network Topology

- 1 Cisco Router
- 2 Cisco 2960 Switches
- 4 Computers

## IP Address Configuration

| Device | IP Address | Default Gateway |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 192.168.2.1 |

Subnet Mask: `255.255.255.0`

## Router Configuration

Configured two FastEthernet interfaces:

- FastEthernet0/0: 192.168.1.1
- FastEthernet0/1: 192.168.2.1

Commands used:

```bash
enable
configure terminal
interface FastEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface FastEthernet0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

end
write memory
```

## Testing and Verification

Used the ping command to verify connectivity between computers in both networks.

Example:

```cmd
ping 192.168.2.10
```

Verified that communication between the two LANs was successful.

## Skills Learned

- IPv4 addressing
- Subnet masks
- LAN configuration
- Cisco router configuration
- Default gateway
- ICMP and ping testing
- Basic network troubleshooting

## Tools Used

- Cisco Packet Tracer

## Project Status
Completed – Beginner Networking Lab.
