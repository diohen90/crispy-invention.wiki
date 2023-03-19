# What is a Port Scanning? 

A port scanner is a computer program that checks network ports for one of three possible statuses – open, closed, or filtered.

Port scanners are valuable tools in diagnosing network and connectivity issues. However, attackers use port scanners to detect possible access points for infiltration and to identify what kinds of devices you are running on the network, like firewalls, proxy servers or VPN servers.

# How does a port scanner work?

A port scanner sends a network request to connect to a specific TCP or UDP port on a computer by sending a packet of network data and records the response.
If we wanted to check if our web server was operating correctly we would check the status of port 80 on that server to make sure it was open and listening.

#Port scanning basics and Techniques

A port scanner sends a TCP or UDP network packet and asks the port about their current status.
There are three types of response:

* 1. Open, Accepted: The computer responds and asks if there is anything it can do for you;
* 2. Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”;
* 3. Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.

# Port Scanning Techniques

## **Ping Scanner**
The simplest port scans are ping scans. A ping is an Internet Control Message Protocol (ICMP) echo request – you are looking for any ICMP replies, which indicates that the target is alive.
## **TCP Half Open**
One of the more common and popular port scanning techniques is the TCP half-open port scan, sometimes referred to as an SYN scan. It’s a fast and sneaky scan that tries to find potential open ports on the target computer.
This scan is hard to detect because it never completes the full TCP 3 way-handshake, the scanner sends a SYN message and just notes the SYN-ACK responses.
## **TCP Connect**
This port scanning technique is basically the same as the TCP Half-Open scan, but instead of leaving the target hanging, the port scanner completes the TCP connection.
## **UDP**
UDP scans are slower than TCP scans, but there are plenty of exploitable UDP services that attackers can use.
UDP scans work best when you send a specific payload to the target. For example, if you want to know if a DNS server is up, you would send a DNS request. For other UDP ports, the packet is sent empty. An ICMP unreachable response means the port is closed or filtered. If there is a service running, you might get a UDP response, which means the port is open. No response could mean that the port is open or filtered.

## **Difference Between TCP and UDP**
Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
UDP is a connectionless protocol so it does not have any error checking but it is faster than TCP, so programs that use UDP just send the data.

## **Stealth Scanning**
When you send a port scan with a packet and the FIN flag, you send the packet and not expecting a response. If you do get an RST, you can assume that the port is closed. If you get nothing back, that indicates the port is open. Firewalls are looking for SYN packets, so FIN packets slip through undetected.

> [Varonis](https://www.varonis.com/blog/port-scanning-techniques)
