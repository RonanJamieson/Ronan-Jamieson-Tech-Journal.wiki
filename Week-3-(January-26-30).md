# Interconnecting The LANS: 
## The Network Bridge:
* A **bridge** can be used in computer networks to interconnect two LANs and separate network **segments**. It is a Layer 2 device, meaning it uses MAC address information to determine the forwarding of data packets. 
* A **segment** is a section of a network separated by bridges, switches, and routers. 
* Only the needed data will be forwarded to the adjacent network segment through the **bridge**, making it possible to isolate/segment network data traffic. 
* **Bridges** are legacy networking devices, but still monitor all data traffic in each of the LAN segments connected to their ports
* A **port** is an input/output connection on a networking device  
* Bridges use MAC addresses to build **bridging tables** of MAC addresses, and **port** location for hosts connect to the **bridge** **ports** by storing the source MAC address as soon as a host talks (transmits a data packet). These MAC addresses are only kept stored if periodic data traffic activity continues from that host on the port, with an expiration timer starting once a MAC address is entered into a **bridge table**
* Bridges monitor the data on their ports to check for **associations** between the destination MAC address of Ethernet frames and any hosts connected to their ports. If an **association** is found, then the data is forwarded to that port. This capacity is in place to isolate data traffic in each segment
* An **association** indicates that the destination address is for a networking device connected to one of the ports on the bridge
* A **Broadcast** is a transmission of data to all connected devices. This creates a potential problem because the computers require time to process each request, and an excessive amount of broadcast being forwarded to a bridge can lead to a **broadcast storm**, which can degrade network performance, leading to a **network slowdown**
* A **Broadcast Storm** is an excessive amount of broadcasts
* A **Network Slowdown** refers to degraded network performance
* A **ARP Cache or ARP Table** is temporary storage on networking devices of MAC addresses recently contacted, so a computer doesn't have to resend an ARP request for a MAC address. 
* **ARP Caches** can be viewed on both Windows and MAC OS by typing arp -a into the command terminal
* A **Transparent Bridge** interconnects two LANs running the same type of protocol
* A **Translation Bridge** is used to interconnect two LANs that are operating two different networking protocols. This type of bridge standardizes the MAC addressing information, so the same address information can be used regardless of the protocol in place
* A modern application of **bridges** is interconnecting LANs using wireless technology with **wireless bridges** to interconnect LANs when the cost of physically connecting them is prohibitive. Otherwise, new network technologies are used as they provide similar abilities to the **bridge** while being more powerful. 

## The Network Switch
* **Network switches** provide a method for isolating collision domains for interconnected LANs, with most new networks using a **layer 2 switch**, which uses MAC addresses, rather than a hub. 
* **Bridges** provide a method for isolating the collision domains for interconnected LANs, but lack the capacity to provide a direct data connection for the hosts. 
* **Hubs** provide a technology for sharing access to the network with all computers connected to its ports in the LAN, but lack the capability to isolate the data traffic and provide a direct data connection from the source to the destination computer. With larger LANs, there is too much data traffic to be shared by the entire network.
* These shortcomings inspired the development of the **layer 2 switch**, which addresses the issues of providing direct data connections, minimizing data collisions, and maximizing the use of a LAN's bandwidth. 
* Being a layer 2 device, **network switches** use either the MAC or Ethernet address for deciding where to forward data packets. 
* **network switches** monitor data traffic on their ports and collect MAC address information in the same way as a bridge by building a table of MAC addresses for the devices connected to their ports.
* Each **switch** connection provides a link with minimal collisions and therefore maximum use of the LAN's bandwidth, which is possible because only the two computers that established the link will communicate over the channel. 
* **Multicast:** Messages are sent to a specific group of hosts on the network

## Ping Command Review:
* The *ping* command is used for verifying that a network connection exists between two computers using the format: ping [ip address in 4 octets], that using the ICMP (Internet Connection Message Protocol). 
* Once a link is established between the two computers, a series of echo requests and echo replies are issued by the networking devices to test how long it takes for the data to pass through the link.
* While the **ping** command is issued to an IP address, the actual delivery of this command to the designated computer requires a MAC address to be identified. If the MAC address does not exist in the issuing computer's **ARP cache**, then an **ARP request** must be broadcast to all connected computers on the LAN, with the computer holding said IP address, then replies with its MAC address, and a direct line of communication is then established.

## Managed Switches:
* **Managed Switches** are password-protected **network switches** that allow the network administrator to monitor, configure, and manage certain network features, such as which computers are allowed to access the LAN via the switch
* **Dynamic Assignment:** MAC addresses are assigned to a port when a host is connected. 
* **Static Addressing:** The MAC address has been manually assigned to a switch port
* **Secure Address:** The switch port will automatically disable itself if a device with a different MAC address connects to the port 
* **Aging Time:** The length of time a MAC address remains assigned to a port
* **Isolating the Collision Domains:** is a term for breaking the network into segments, where a segment is a portion of the network where the data traffic from one part of the network is isolated from the other networking devices. 
* By **isolating the collision domains** **network switches** have increased data transfer speeds and throughput due to the LAN bandwidth not being shared and chances of data collision being minimized. This reduced latency means that data packets arrive at their destination more quickly
* **switches** learn MAC addresses of connected networking by extracting them from the headers of transmitted Ethernet data packets. The extracted MAC address is then mapped to the port where the data packet came in, with this information being stored in a **Content Addressable Memory (CAM)**
* **Content Addressable Memory (CAM):** A table of MAC addresses and port mapping used by the **switch** to identify connected networking devices, with the information remaining as long as the device connected to the switch port is active. 
* If a destination MAC address is not stored in CAM, the packet is transmitted out all switch ports except the port where the packet was received, this is called **flooding**
* While **switches** minimize collision domiain they do not reduce the  **broadcast domain** where any network broadcast sent over the network will be seen by all networking devices in this domain. 
* There are two modes used in a **switch** to forward frames:
* **Store-and-Forward:** The entire frame of data is received before any decisions are made regarding forwarding the data packet to its destination. This causes **switch latency** because both the destination and source MAC addresses must be extracted from the packet, and the entire packet must be received before it's sent to its destination. One advantage of this mode is that data packets are checked for errors by the switch before being sent to their destination. One disadvantage is that longer data packets will have greater **switch latency** 
* **Cut-Through:** The data packet is forwarded to the destination as soon as the destination MAC address has been read, minimizing **switch latency**; however, there is no error detection provided by the switch. There are two forms of **cut-through** switching
* **Fast Forward:** This mode offers the minimum switch latency, with data being sent as soon as the destination MAC address is extracted
* **Fragment-Free:** In this mode, fragment collisions are filtered out by the switch, which occur within the first 64 bytes of the data traffic. 
* **Adaptive Cut-Through:** A combination of **store-and-forward** and **cut-through** with **cut-through** being used until an **error theshold** has been exceeded with the **switch** then changing to **store-and-forward**. 
* **Error Threshold:** The point where the number of errors in the data packets has reached a threshold and the switch changes from **cut-through** to **store-and-forward**
* **Switch latency:** The length of time a data packet takes from the time it enters the switch until it exits. 

## Multilayer Switches:
* **Mutlayer Switches** are new switches that offer further improvements to the performance of computer networks operating at layer 2, but with functions at the higher layers
* An example is a **Layer 3 switch**, which still works at layer 2 while also working on the network layer (Layer 3) and uses IP addressing for making decisions to route data packets. 
* The primary difference between **Multilayer switches** and regular ones is how they handle packet switching, with basic routers using a programmed microprocessor and **multilayer switches** using application-specific integrated circuits (ASICs), offering a significant reduction in processing time.
* The processing time of layer switches can be so fast that it has **wire speed routing**, which is where data packets are processed as quickly as they arrive 

## The Router: 
* **The Router** is a layer 3 device that uses the **network address** (layer 3 address) and is the most powerful networking device used today to interconnect LANs.
* Layer 3, or the network layer, is responsible for handling the **network address**, which is also called a **logical address**, rather than being a physical address like a MAC address, where the MAC address is embedded into the network interface card
* **Logical Address:** Describes the IP address location of the network and the address location of the host in the network
* **Routers** are configured to know how to route data packets entering or exiting the LAN, which is different from **bridges** and **layer 2 switches** that use Ethernet packets to make decisions regarding forwarding data packets to hosts physically connected to their ports.
* **Routers** can be used to interconnect networks that use the same protocol or even different layer 2 technologies, such as Ethernet and token ring, making it possible to interconnect LANs all across the country and work with many different networking protocols
* **Routers** have, by definition, a minimum of 3 ports, which are bidirectional, meaning that data can enter and exit the same router port. 
* Router Interface:** The physical connection where the **router** connects to the network, the **rounter** ports
* **Media Converter:** Used to adapt a layer 1 (physical layer) technology to another layer 1 technology

## Interconnecting LANs with the **router**:
* **Enterprise Network:** Term used to describe the network used by a large company
* By using the **network/logical address**, **routers** are able to send information to a destination without knowing the MAC address of the computer.
* The **router** interface provides a way to access the router for configuration either locally or remotely, and is provided for making serial connections to the router and other devices that require a serial communications link. 
* **Routing Table:** Keeps track of the routes to use for forwarding data to its destination
* **Gateway:** The term used to describe the networking device that enables hosts in a LAN to connect to networks (and hosts) outside the LAN

## Address Resolution Protocol (ARP):
* When computer A wants to communicate with computer C without knowing its MAC address, it will send an ARP request looking for the physical address of the IP address of computer C, and will receive a reply containing said physical address. This is an ARP broadcast.
* ARP Caches are used to store the MAC addresses of recently resolved IP addresses, as it would be inefficient to send an ARP broadcast every time.

## ARP and Default Gateway:
* When a system tries to connect to a system on a different network, the system sends an ARP request to the default gateway:
1. The Layer 2 Header (source and destination MAC) is always addressed for direct NIC-to-NIC communication, so even if the packet is intended for google the destination MAC will always be the next NIC
2. As a packet crosses networks, the layer 3 header (IP) stays the same, but the layer 2 header (MAC) is rewritten as it crosses each router

## ARP and "Broadcast Domains"
* If systems need to ARP broadcast to talk to a new system on the same network, how large can those networks be?
* On modern networks, ARP and other broadcasts will cause problems with more than a few thousand hosts, so we create different networks
