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
