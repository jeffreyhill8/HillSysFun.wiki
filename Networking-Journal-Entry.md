**Networking Overview -** \
Networks are all around us, they are two or more devices that have the capability to communicate with one another as well as share resources. Networks allow computer users to share files, browse the internet, share printers, modems, or scanners and more. Some examples of Networks surrounding us include. 
- Telephone Networks 
- Air Traffic Control Network 
- Cellular Networks 
- Network of roads and interstates 
- Etc. 

**Network Topologies -** \
A network topology is the way that the network is wired. There are numerous different types of network topologies, these include star topology, extended star topology, hierarchical topology, ring topology, bus topology, and mesh topology. For some bigger businesses and networks they also use a combination of different topologies for a single network so you may end up mismatching them. For a star topology every computer is wired into the switch or hub, if any computer fails then the network will stay up but if the hub or switch fails then the entire network will go down. Ethernet star topologies are the most common type of LAN network. 

**The OSI Model -** \
The OSI model is a model for network communication created by the international organization for standardization. \
**Layer 1** - Physical - How the different transmission media are arranged and interconnected \
**Layer 2** - Data Link - How network devices that use different languages communicate with one another \
**Layer 3** - Network - How a network device contacts another network device \
**Layer 4** - Transport - How and when data gets transmitted across the network \
**Layer 5** - Session - How data is sent to the correct device \
**Layer 6** - Presentation - How it is known if the network data was received properly \
**Layer 7** - Application 

Each layer of the OSI model uses the layers below it other than the physical layer which is at the bottom. They are able to give function to one another which means if a layer such as the network layer was gonna function it is going to use the data link layer to help in accomplishing its goals and same goes with all of the other Layers in the OSI model. For each layer that it goes up more and more data is going to be found and more data is going to be usable. 

**The TCP/IP Model -** \
Transmission Control Protocol/Internet Protocol is the protocol suite used in networks today. It is the most common network protocol and is required when accessing the Internet. The TCP/IP protocol suite is the standard protocol for most companies and homes and consists of protocols such as the TCP protocol, IP protocol, Dynamic Host Configuration protocol, File Transfer Protocol, as well as Hypertext Transfer Protocol, as a couple of examples. Instead of the seven layers that the OSI model has, the TCP/IP protocol has only 4 layers. These four layers consist of Application, Transport, Internet, and Network Access 

**Application -** TCP/IP-based application layer protocols format data specific for the purpose. \
**Transport -** Add port numbers in the header, so the computer can identify which application sends the data. \
**Internet -** Sometimes called the internetwork layer, IP is the most common internet layer protocol \
**Network Access -** Defines how to format the data for the type of network used 

**Network Addressing -** \
**MAC Address -** A 48-bit unique number that is burned into a chip located on a NIC and is represented in hexadecimal, unique for every computer on a network, known as a layer 2 address or a physical address \
**IP Address -** There are two type, IPv4 and IPv6. IPv4 is most common IP addressing used on LANs and is a 32-bit number that is entered into a NIC's configuration parameters, used when multiple networks are connected or when accessing internet. IPv6 addresses are 128 bits in length and shown in hexadecimal format, they are usually used by corporate devices and some internet service providers. Nowadays computers are given both an IPv4 and an IPv6 address.

**Network Troubleshooting -** \
Determine how many devices are affected by a problem, if several computers are having the same problem it will be handled differently then if only a single computer is having a problem. \
If network port is suspect try another cable or use a loopback plug to test the port 
Ping command is a great way to test if something is on the network. \
Tracert is another command commonly used in numerous environments to track the path a packet takes through the network \
nslookup is a command used to help DNS server troubleshooting \
net command is used to manage mostly everything on a network from command prompt 

**How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.** \
I would consider Champlain's network to be a WAN network, this is because even though Champlain consists of LAN networks such as the Cyber LAN and many others a wide area network is what connects all these local area networks together making it a network as a whole. So in all Champlain does have LAN networks but I would classify it as a WAN network.

**Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.** \
I would probably consider the OSI model to be slightly more useful when describing networks. The reason I say that is mainly because the OSI model is just more descriptive, due to there being more models in the OSI model rather then TCP/IP it gives more information about the network and everything you would need to know about it.

**Suppose Champlain College was given a Class A network ID for its network (i.e., it had 224 addresses to assign to computers).  Give one reason why this would be a good thing, and one reason why this might be a bad thing.** \
The reason why you might want a class A network ID is it gives you over 16 million hosts so if you are running an incredibly large company and need to be able to run a lot of hosts on few networks then a class A network ID would work great, however if you were looking for a network ID that will give you access to more networks and less hosts then you might want to look for a class B or C network ID rather than a class A due to class A not giving you access to that many networks. 