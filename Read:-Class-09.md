# Traffic Mirroring

1. What are the differences between SPAN and TAP?

* A network TAP (Terminal Access Point) is a hardware device which can passively capture traffic on a network. It is commonly used to monitor the traffic between two points in the network. If the network between these two points consists of a physical cable, a network TAP may be the best way to capture traffic.
It has at least three ports: an A port, a B port, and a monitor port. To place a tap between points A and B, the network cable between point A and point B is replaced with a pair of cables, one going to the TAP’s A port, the other one going to the TAP’s B port. The TAP passes all traffic between the two network points, so they are still connected to each other. The TAP also copies the traffic to its monitor port, thus enabling an analysis device to listen.

* SPAN or roving analysis, is a method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLAN) of a switch to another port where the analysis device is connected. Port mirroring can be managed locally or remotely.
To configure port mirroring, an administrator selects one or several ports from which all packets will be copied (source ports) and another port or ports where the copies of the packets will be sent (destination port).
The administrator can include either all packets in the port mirroring or only the transmitted /received packets. In case both transmitted and received packets are included, a packet going from a first monitored port to another monitored port will be copied twice to the destination port. This will have an impact on the measures and performance provided by the analysis device (e.g., retransmission rates, response times). APS captures and evaluates the data without any impact on the original traffic.

2. What types of network devices can support network traffic mirroring?

* Routers and Switches

3. How can network traffic mirroring be used for network security?

* It can be used to detect any malicious traffic going into the network or out of the network by analyzing the packets.

4. Are there any legal or ethical considerations when using network traffic mirroring?

* There are legal considerations, for example we can use a mirroring port to do data theft or see what the users on the network are doing by checking what websites they are visiting, to where it is being sent and received and to whom it is being sent.
Port mirroring should mostly be used to analyze any malicious traffic coming in and out of our Network and to troubleshoot any issues we may have.