md
## Reading 5

[What is an SMB Port? A Detailed Description of Ports 445 + 139] (https://www.upguard.com/blog/smb-port)

# We use the command line tool every day during class and potentially in our work enviroment. 

# The advantages of a command-line interface are: greater control of an OS or application; faster management of many operating systems; ability to store scripts to automate regular tasks; basic command-line interface knowledge to help with troubleshooting, such as network connection issues.

 # TCP port 449 uses the Transmission Control Protocol. TCP is one of the main protocols in TCP/IP networks. TCP is a connection-oriented protocol, it requires handshaking to set up end-to-end communications. Only when a connection is set up user's data can be sent bi-directionally over the connection. Attention! TCP guarantees delivery of data packets on port 449 in the same order in which they were sent. Guaranteed communication over TCP port 449 is the main difference between TCP and UDP. UDP port 449 would not have guaranteed communication as TCP. UDP on port 449 provides an unreliable service and datagrams may arrive duplicated, out of order, or missing without notice. UDP on port 449 thinks that error checking and correction is not necessary or performed in the application, avoiding the overhead of such processing at the network interface level. UDP (User Datagram Protocol) is a minimal message-oriented Transport Layer protocol (protocol is documented in IETF RFC 768). Application examples that often use UDP: voice over IP (VoIP), streaming media and real-time multiplayer games. Many web applications use UDP, e.g. the Domain Name System (DNS), the Routing Information Protocol (RIP), the Dynamic Host Configuration Protocol (DHCP), the Simple Network Management Protocol (SNMP). TCP vs UDP - TCP: reliable, ordered, heavyweight, streaming; UDP - unreliable, not ordered, lightweight, datagrams.

 # Port 139: SMB originally ran on top of NetBIOS using port 139. NetBIOS is an older transport layer that allows Windows computers to talk to each other on the same network.

