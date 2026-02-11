# Interconnecting The LANS: 
## The Network Bridge:
* A **bridge** can be used in computer networks to interconnect two LANs together and sperate network **segments**. It is a Layer 2 device meaning it uses MAC address information to determine the forwarding of data packets. 
* A **segment** is a section of a network separated by bridges, switches, and routers. 
* Only needed data will be forwarded to the adjacent network segment through the **bridge** making it possible to isolate/segment network data traffic. 
* **Bridges** are legacy networking devices but still monitor all data traffic in each of the LAN segments connected to its ports
* A **port** is an input/output connection on a networking device  
* Bridges use MAC addresses to build **bridging tables** of MAC addresses and **port** location for hosts connect to the **bridge** **ports** by storing the source MAC address as soon as a host talks (transmits a data packet). These MAC addresses are only kept stored if periodic data traffic activity continues from that host on the port with an expiration timer starting once a MAC address is entered into a **bridge table**
* Bridges monitor the data on its ports to check for **associations** between the destination MAC address of Ethernet frames to any hosts connected to its ports, if an ** association** is found then the data is forwarded to that port. This capacity is in place to isolate data traffic in each segment
* An **association** indicates that the destination address is for a networking device connected to one of the ports on the bridge
* A **Broadcast** is a transmission of data to all connected devices. This creates a potential problem because the computers require time to process each request and an excessive amount of broadcast being forwarded to a bridge can lead to a **broadcast storm** which can degrade network performance leading to a **network slowdowm**
* A **Broadcast Storm** is an excessive amount of broadcasts
* A **Network Slowdown** refers to degraded network performance
* A **ARP Cache or ARP Table** is temporary storage on networking devices of MAC addresses recently contacted so a computer doesn't have to resend a ARP request for a MAC address. 
* **ARP Caches** can be viewed on both windows and MAC OS by typing arp -a into the command terminal
* A **Transparent Bridge** interconnects two LANs running the same type of protocol
* A **Tranlation Bridge** is used to interconnect two LANs that are operating two differnt networking protocols. This type of bridge standardizes the MAC addressing information so the same address information can be used regardless of the protocol in place
* A modern application of **bridges** is interconnecting LANs using wireless technology with **wireless bridges** to interconnect LANs when the cost of physically connecting them is prohibitive. Otherwise new network technologies are used as they provide similar abilities to the **bridge** while being more powerful. 
