# NGINX

NGINX is open source software for web serving, reverse proxying, caching, load balancing, media streaming, and more. It started out as a web server designed for maximum performance and stability. In addition to its HTTP server capabilities, NGINX can also function as a proxy server for email (IMAP, POP3, and SMTP) and a reverse proxy and load balancer for HTTP, TCP, and UDP servers.

![NGINX](https://www.nginx.com/wp-content/uploads/2015/06/infographic-Inside-NGINX_nonblocking.png)

The worker waits for events on the listen and connection sockets.
* Events occur on the sockets and the worker handles them;
* An event on the listen socket means that a client has started a new connection, the worker creates a new connection socket.
* An event on a connection socket means that the client has made a new move. The worker responds promptly.

A worker never blocks on network traffic, waiting for the client to respond. When it has made its move, the worker immediately proceeds to other clients where moves are waiting to be processed, or welcomes new clients in the door.

NGINX scales very well to support hundreds of thousands of connections per worker process. Each new connection creates another file descriptor and consumes a small amount of additional memory in the worker process. There is very little additional overhead per connection. NGINX processes can remain pinned to CPUs. Context switches are relatively infrequent and occur when there is no work to be done.

# Network Architectures

## Three tier architecture

This architecture is separate by three sections:
* Core is the center of the network where we can have web servers, databases and applications;
* Distribution is a midpoint between the core and the users it manages the communications between switches and the path to the end users;
* Access is where users connect and where we have our endpoints.

![Three tier](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.wwt.com%2Fapi%2Fattachments%2F5e31b1d86318960086b65791%2Fthumbnail%3Fwidth%3D1000&f=1&nofb=1&ipt=fb24c9e0e52e6e940a54be930cb04dd09cf03f144fda30fec06c1edee35593f7&ipo=images)

## SDN (Software Defined Networking)

On a software networking we virtualize the concept of a physical network similar with what we-ve done with virtual servers.
* Network devices have different functional planes of operation like data control and management planes;
* Splits functions into separate logical units by extending the functionality and management of a single device;
* Perfectly designed for the cloud;
* Infrastructure layer / Data plane processes the network frames and packets it can also be in charge of forwarding, trunking, encrypting and NAT;
* Control Layer / Control plane manages routing tables, session tables, NAT tables and Dynamic routing protocols;
* Application layer / Management plane is where we configure and manage the device.

![SDN](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%3Fid%3DOIP.MFxlb-PVj9VRxQ-fWdjopgHaE8%26pid%3DApi&f=1&ipt=83687c3bd25e51a1e75ac524ec2bc9211ca763258b0b9ccdaabe9fabd790bd57&ipo=images)

## Spine and Leaf architecture

Each leaf switch connects to each spine switch, this is where have services that connect to leaf switches that ultimately connect to spine switches.
The leaf switches don't connect to each other they all connect to the spine an the spine determines where the traffic goes from there.

![Spine and Leaf](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fciscolicense.com%2Fwp-content%2Fuploads%2F2021%2F07%2FCisco-Spine-and-Leaf-Architecture-01.jpg&f=1&nofb=1&ipt=cd60021166e46085f8bcd07d6a74782c7970ac9b460069370936acc37506abc1&ipo=images)

# Network Devices
![Network Devices](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.itrelease.com%2Fwp-content%2Fuploads%2F2021%2F06%2FTypes-of-network-devices.jpg&f=1&nofb=1&ipt=816d21ce41d05d0e602d1c2b5965cad16fcd92c173ad30f5a34d85374e06fa0e&ipo=images)

# Network Connectors

![Network connectors](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fipcisco.com%2Fwp-content%2Fuploads%2F2019%2F11%2FNetwork-Connectors-600x550.png&f=1&nofb=1&ipt=2f274f81137502fc90ea79a5a145bf269a8e6180563041fd420267d5ec549b21&ipo=images)

# Ethernet Standards

![Ethernet Standards](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fwww.computer-networking-success.com%2Fimages%2Fethernet-standard.png&f=1&nofb=1&ipt=d33827c022b753315dd26cbb84794caa1f433a72da93771db43bde3e438a86e4&ipo=images)