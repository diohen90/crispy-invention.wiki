# OSI Model (Open Systems Interconnection Reference Model) 

The OSI model is a series of layers through which computer systems use to communicate, it has been created to provide a standard between the different existing systems to support the emergence of new and diverse networks. It consists of seven layers:

* 7 - Application
* 7. Is responsible for how the information received or sent is viewable by the user by using HTTP, FTP, SMB/CIFS, TFTP, and SMTP protocols
* 6 - Presentation
* 6. Is responsible for establishing data formatting and translation into a format specified by the Application layer, it is also responsible for data encryption, decryption, compression and decompression
* 5 - Sessions
* 5. Is responsible to start, restart and stop communication between computers
* 4 - Transport
* 4. Is responsible for data transmission and how it is delivered, it uses the protocols TCP (Transmission Control Protocol) and UPD (User Datagram Protocol)
* 3 - Network
* 3. Is the layer responsible for IP addresses and routing of data
* 2 - Data Link
* 2. Is responsible by establishing a link and move data between the different computers by using a MAC address (Media Access Control), establishes the protocols for data transmission and fragments frames to traverse different networks
* 1 - Physical
* 1. It is everything that involves physical connections to the system, like for example signaling, cabling, connectors


# Wireshark

Wireshark is a network protocol analyzer it's purpose is to capture packets from a network connection.
It is a tool mostly used to troubleshoot network issues but can also be used to understand network traffic and how communication is performed by particular protocols and where it goes wrong when certain issues occur.
Wireshark does three things:

* 1 Packet Capture: Wireshark listens to a network connection in real time and then grabs entire streams of traffic;
* 2 Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, we can obtain just the information we require to see.
* 3 Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.

## Things I want to know more about
