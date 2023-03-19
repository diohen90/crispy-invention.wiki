# What is Routing?
Network routing is an important process of selecting a path across one or more networks. The principles of routing can apply to any type of network, from telephone networks to public transportation. In packet-switching networks, such as the Internet, routing selects the paths for Internet Protocol (IP) packets to travel from their origin to their destination. These Internet routing decisions are made by routers.

Every router has a list of directions, and when a packet is inbound, the router evaluates the destination IP address and then determines what the best route might be based on this predetermined list of routes. The packet then makes its way to the next router, and that router performs the same lookups to its routing table, and determines where its next route might be. Any device that needs to make a decision on where traffic goes has a routing table.

# Routing Technologies
## The Hop
A packet is sent through a router and when it gets to it's next gateway it will verify if it is the correct destination, if it is not the correct destination then the packet will hop to another router and to another one until it reach's it's final destination.
When the packet is hoping between routers it has a "time to live" which is a counter inside the IPv4 packet, between hops the counter will decrease number by number until it reach's zero, if the counter reach's zero the router will discard the package.

## Routing Protocols
IP: The Internet Protocol (IP) specifies the origin and destination for each data packet. Routers inspect each packet's IP header to identify where to send them.

BGP: The Border Gateway Protocol (BGP) routing protocol is used to announce which networks control which IP addresses, and which networks connect to each other. The large networks that make these BGP announcements are called autonomous systems.
BGP is a dynamic routing protocol.

OSPF: The Open Shortest Path First (OSPF) protocol is commonly used by network routers to dynamically identify the fastest and shortest available routes for sending packets to their destination.

RIP: The Routing Information Protocol (RIP) uses "hop count" to find the shortest path from one network to another, where "hop count" means number of routers a packet must pass through on the way.

Other interior routing protocols include EIGRP (the Enhanced Interior Gateway Routing Protocol, mainly for use with Cisco routers) and IS-IS (Intermediate System to Intermediate System).

#Network Topologies

![Topologies](https://www.swissns.ch/site/wp-content/uploads/2017/06/network-topologies.png)