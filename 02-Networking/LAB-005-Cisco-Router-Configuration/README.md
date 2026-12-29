# Cisco Packet Tracer – Network Topology & Router Configuration Lab

**Date:** December 9, 2026  
**Certification Track:** Cisco CCNA 200-301  
**Difficulty:** Beginner  
**Environment:** Cisco Packet Tracer

## Lab Overview

This lab focused on designing multiple network topologies, configuring Cisco routers through the Command-Line Interface (CLI), implementing basic device security, and identifying network configuration issues through troubleshooting.

## Lab Objectives

- Design multiple Local Area Network (LAN) topologies.
- Identify appropriate networking devices and Ethernet cables.
- Navigate Cisco Internetwork Operating System (IOS) configuration modes.
- Configure basic router security settings.
- Verify and save device configurations.
- Identify missing Internet Protocol (IP) addressing through troubleshooting.

## Equipment and Tools

| Device | Quantity |
|---|---:|
| Cisco 2960-24TT switches | 5 |
| Cisco 2901/2911 routers | 3 |
| Personal computers | 15 |
| Cloud-PT | 1 |
| Copper straight-through cables | Multiple |
| Copper crossover cables | Multiple |

## Network Topologies

### Topology 1 – LAN with Simulated Internet

- Connected three computers to a switch.
- Connected the switch to a router.
- Connected the router to a Cloud-PT device to represent an external network.

### Topology 2 – Router-Connected LANs

- Created two separate LAN segments.
- Connected three computers to each switch.
- Connected both switches to a central router to establish the foundation for future inter-network communication.

### Topology 3 – Extended LAN

- Connected two switches using a copper crossover cable.
- Connected six computers across both switches.
- Connected a router to the extended network.

## Cisco CLI Configuration

The following commands were successfully executed on a Cisco 2901 router.

```text
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#enable password CCNA
R1(config)#service password-encryption
R1(config)#enable secret CISCO
R1(config)#exit
R1#disable
R1>enable
Password:
R1#show running-config
R1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

### Command Breakdown

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode. |
| `configure terminal` | Enter global configuration mode. |
| `hostname R1` | Assign a device hostname. |
| `enable password` | Configure a privileged-mode password. |
| `service password-encryption` | Apply weak, reversible encryption to supported plaintext passwords. |
| `enable secret` | Configure a hashed privileged-mode password. |
| `exit` | Return to the previous configuration mode. |
| `disable` | Return to user EXEC mode. |
| `show running-config` | Display the active device configuration. |
| `copy running-config startup-config` | Save the active configuration for future restarts. |

*The passwords used in this lab are demonstration credentials and are not intended for production environments.*

## Troubleshooting and Findings

### Issue 1 – Missing IP Address

While inspecting an end device, I independently executed the following command:

```cmd
ipconfig /all
```

**Finding:** The end device did not have an assigned IP address.

**Analysis:** Connecting an end device to a switch does not automatically provide IP addressing. Devices require either manual IP configuration or a configured Dynamic Host Configuration Protocol (DHCP) service.

**Next step:** Assign appropriate IP addresses and subnet masks before testing network connectivity.

### Issue 2 – Disabled Router Interfaces

While reviewing the router's running configuration, the following interface settings were identified:

```text
interface GigabitEthernet0/0
 no ip address
 shutdown
!
interface GigabitEthernet0/1
 no ip address
 shutdown
```

**Finding:** Both router interfaces were administratively disabled and lacked IP addresses.

**Next step:** Configure interface IP addresses and enable the interfaces using the `no shutdown` command.

### Issue 3 – CLI Syntax Errors

Incorrect command syntax initially resulted in configuration-saving errors.

```text
% Invalid input detected at '^' marker.
```

I corrected the syntax and successfully executed:

```text
copy running-config startup-config
```

The router confirmed that the configuration was successfully saved.

## Skills Demonstrated

- Network topology design
- Networking device identification
- Ethernet cabling
- Cisco IOS CLI navigation
- Basic router security configuration
- Configuration verification and persistence
- Network troubleshooting
- IP configuration inspection
- Command syntax troubleshooting
- Identification of disabled network interfaces

## Lab Outcome

Successfully constructed three network topologies, implemented basic router security configurations, verified and saved router settings, and independently identified missing IP addressing on an end device.

Full end-to-end connectivity has not yet been established. This lab serves as a foundation for future IP addressing, switching, routing, and connectivity testing exercises.

## Future Enhancements

- Configure static IPv4 addresses.
- Configure router interfaces.
- Assign default gateways.
- Test connectivity using `ping`.
- Examine Media Access Control (MAC) address tables.
- Configure routing between separate networks.
- Establish simulated external network connectivity.

## Certifications and Professional Development

- CompTIA Security+ — Certified
- Cisco Certified Support Technician (CCST) Cybersecurity — Certified
- Cisco Certified Network Associate (CCNA) — In Progress

This lab is part of my ongoing hands-on professional development in networking, cybersecurity, and information technology infrastructure.

## Network Topology Evidence
![LAN Topology](LAN%20TOPOLOGY%20%281%29.png)

## Cisco Packet Tracer Project
## Cisco Packet Tracer Project

[Download Packet Tracer Project](Lab_04_Network_Topology%20Lab%20%281%29.pkt)
