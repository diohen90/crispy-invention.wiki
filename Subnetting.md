# Network Segmentation

Network segmentation is when different parts of a network are separated by devices like bridges, switches and routers.

* Segmentation is required to limit the access to the network for only those who really need it.

* It is also required for protection of the network from eventual widespread cyberattacks by making it harder for the attackers to retrieve any information or possibly create a DOS (Denial of Service).

* Segmentation also helps with the network performance by reducing the number of users in specific zones.

# CIDR Block
A CIDR block is a range of IP addresses, when creating a network the aim is to make sure there are enough available IP addresses for each use case without making the CIDR block too large and wasteful.

IPv4 for example is usually  represented as a four 8-bit decimal number or octets, for example 127.0.0.1 usually represents the local host of a system.

An 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255.
All four octets together add up to 32 bits, for a range of 0.0.0.0–255.255.255.255. In CIDR notation, this full range would be represented as 0.0.0.0/0. The final digit after the “/” represents how many bits make up the mask.

A CIDR block of 10.0.0.0/16 means half of the available bits for the mask are being used, this gives us a range of 10.0.0.0 - 10.0.255.255.
This CIDR block gives us a range of 65,536 IP addresses we can use (2¹⁶).

# Classful Subnetting

![](https://www.practicalnetworking.net/wp-content/uploads/2019/11/ip-address-classes.png)

# VLAN and Trunking

Virtual Local Area Networks (VLAN) provide segmentation within the switch. We have some interfaces that are configured for one VLAN and we have other interfaces that are configured for a second VLAN. This still maintains separation of the broadcast domains. The first devices can’t communicate to the second devices, and vice versa, but the separation is now done logically inside of the switch rather than physically across multiple switches.

It is possible to carry multiple VLANs through a single network link through the use of a trunking protocol. To allow for multiple VLANs on one link, frames from individual VLANs must be identified, the most common and preferred method is IEEE 802.1Q.
This protocol adds a VLAN header in the frame so it can identify to which VLAN it belongs and send the packet to the correct device.




