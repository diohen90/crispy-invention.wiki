# NAT
To access the Internet, one public IP address is needed, but we can use a private IP address in our private network. The idea of NAT is to allow multiple devices to access the Internet through a single public address. To achieve this, the translation of a private IP address to a public IP address is required. Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts.

Generally, the border router is configured for NAT i.e. the router which has one interface in the local (inside) network and one interface in the global (outside) network. When a packet traverse outside the local (inside) network, then NAT converts that local (private) IP address to a global (public) IP address. When a packet enters the local network, the global (public) IP address is converted to a local (private) IP address. 

![NAT](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c7/NAT_Concept-en.svg/1200px-NAT_Concept-en.svg.png)

# Network Types
* Personal Area Network (PAN) is the most basic type of computer network. This network is restrained to a single person, that is, communication between the computer devices is centered only to an individual’s work space. PAN offers a network range of 10 meters from a person to the device providing communication.

* Local Area Network (LAN) is the most frequently used network. A LAN is a computer network that connects computers together through a common communication path, contained within a limited area, that is, locally. A LAN encompasses two or more computers connected over a server. The two important technologies involved in this network are Ethernet and Wi-fi

* Wireless Local Area Network (WLAN) is a type of computer network that acts as a local area network but makes use of wireless network technology like Wi-Fi. This network doesn’t allow devices to communicate over physical cables like in LAN but allows devices to communicate wirelessly.

* Wide Area Network (WAN) is a type of computer network that connects computers over a large geographical distance through a shared communication path. It is not restrained to a single location but extends over many locations. WAN can also be defined as a group of local area networks that communicate with each other.

* Metropolitan Area Network (MAN) is larger than a LAN but smaller than a WAN. This is the type of computer network that connects computers over a geographical distance through a shared communication path over a city, town or metropolitan area.

* Campus Area Network (CAN) is bigger than a LAN but smaller than a MAN. This is a type of computer network which is usually used in places like a school or college. This network covers a limited geographical area that is, it spreads across several buildings within the campus.

* Storage Area Network (SAN) is a type of computer network that is high speed and connects groups of storage devices to several servers. This network does not depend on LAN or WAN. Instead, a SAN moves the storage resources from the network to its own high-powered network. A SAN provides access to block-level data storage.

* System Area Network (SAN) is a type of computer network that connects a cluster of high-performance computers. It is a connection-oriented and high bandwidth network. A SAN is a type of LAN that handles high amounts of information in large requests. This network is useful for processing applications that require high network performance.

# IPv4 and IPv6 Addressing
![IPv4 ](https://media.fs.com/images/community/upload/kindEditor/202110/07/ipv4-adress-1633571300-dsz7s7aL9Q.png)
![IPv6](https://media.fs.com/images/community/upload/kindEditor/202110/07/ipv6-address-1633571321-vaS1xaeWr9.png)



Source
[NAT](https://www.geeksforgeeks.org/network-address-translation-nat/)
[Network Types](https://www.geeksforgeeks.org/types-of-computer-networks/)