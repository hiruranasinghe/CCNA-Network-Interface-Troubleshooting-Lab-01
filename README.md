# CCNA-Network-Interface-Troubleshooting-Lab-01
Practical Cisco Packet Tracer lab covering network interface troubleshooting
# CCNA Network Interface Troubleshooting Lab 01

## Project Overview

This project demonstrates basic Cisco network interface configuration and troubleshooting using Cisco Packet Tracer.

The purpose of this lab is to understand switch interface statuses, identify common network connectivity issues, and perform basic troubleshooting.

## Objectives

- Configure a Cisco switch.
- Assign a management IP address.
- Enable switch interfaces.
- Verify network connectivity using ping.
- Identify different interface statuses.
- Understand administrative shutdown and disconnected ports.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Ethernet cables
- IPv4 Addressing
- Basic Switching

## Network Configuration

| Device | Interface | IP Address |
|---|---|---|
| Switch SW1 | VLAN 1 | 192.168.1.1/24 |
| PC1 | Ethernet | 192.168.1.10/24 |
| PC2 | Ethernet | 192.168.1.20/24 |

## Troubleshooting Scenarios

### 1. Network Topology
Created a basic network topology using a Cisco switch and end devices.

### 2. Ping Connectivity Test
Verified connectivity between devices using the ping command.

### 3. Interface Status Verification
Used Cisco IOS commands to check interface status.

### 4. Administratively Down
Simulated an administratively disabled switch port and investigated the issue.

### 5. Not Connected
Investigated a disconnected switch interface.

## Cisco IOS Commands Used

```cisco
enable
configure terminal
hostname SW1

interface vlan 1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface range fastEthernet 0/1-2
no shutdown
end
```

### Verification Commands

```cisco
show ip interface brief
show interfaces status
show vlan brief
show running-config
ping 192.168.1.1
```

## Screenshots

### Network Topology
![Network Topology](screenshots/01-topology.png)

### Ping Test
![Ping Test](screenshots/02-ping.png)

### Interface Status
![Interface Status](screenshots/03-interface-status.png)

### Administratively Down
![Administratively Down](screenshots/04-admin-down.png)

### Not Connected
![Not Connected](screenshots/05-notconnect.png)

## Learning Outcomes

- Understood basic Cisco switch configuration.
- Learned how to verify interface status.
- Practiced basic network troubleshooting.
- Understood the difference between administratively down and not connected interfaces.

## Author

Network Engineering Lab Practice
