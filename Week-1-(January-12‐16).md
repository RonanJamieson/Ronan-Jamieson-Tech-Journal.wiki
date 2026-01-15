# Protocol and Topology:
## A **Protocol** is a particular set of rules that governs communication between devices or applications to convey specific sets of information
## A **Topology** is the network architecture used for interconnecting networking equipment:
### **Bus Topology:** Network data traffic is carried over a single common data link. While they are easy to set up, they are also very vulnerable, as if the main wire breaks, the whole network is shut down.
### **Star Topology:** All network devices connect to a central hub or switch, but do not share any data connections to or from the central hub or switch. If one networking device breaks, the rest are unaffected; however, if the central hub or switch breaks, it takes down the whole network.
### **Mesh Topology:** All network devices are heavily interconnect creating redundant and expensive traffic paths, but this system ensures that if one device goes down, the rest keep running due to said redundancies. 

# **The Open System Interconnect (OSI) Model:**
## The OSI reference model was developed in 1984 to enable different types of networks to be linked together.
## The model contains 7 layers that together provide a framework for networking that ensures compatibility in both the network hardware and software.
## A network administrator uses the OSI model to troubleshoot network problems by verifyingthe functionality of each layer, which often involves the administrator isolating which layer the network problem occurs on.
## **The 7 Layers are as follows:**
### 1. Physical: Addresses the physical hardware by providing the electrical and mechanical connections to the network. Examples of technologies present in this layer are NICs, fiber optic cable, hubs, bits, and repeaterscoopers
### 2. Data Link: This layer is a type of network and handles error recovery and flow control (synchronization). Often referred to as the media access control layer, this layer is where MAC addressing is defined, as well as the Ethernet 802.3 standard. Additionally, this layer addresses the size of packets and frames.
### 3. Network: Involves moving data to a specific location/s. Accepts outgoing messages and combines messages or segments into packets that are then assigned a header that includes routing information, which uses logical addressing. Technologies related to this layer are IP and IPX Packets. 
### 4. Transport: Is concerned with message integrity between a source and destination. This layer also segments/assembles packets and handles flow control. Examples of this layer are TCP and UDP. 
### 5. Session: Provides control functions that are necessary to establish, manage, and terminate connections with/between ports. Examples of this layer are NFS and SQL
### 6. Presentation: This layer involves data representation, encryption, and decryption. It translates the message from one code to another if necessary for the next layer. This layer is also responsible for data compression and encryption. Examples of this layer are ASCII, JPEG, ETC.
### 7. Application: This layer interacts with the OS and is the layer where application programs interact with the network and the user. Involves the interpretation of requests and determines what information is needed to support said request. Examples of technology are HTTP, FTP, and SMTP (email)

# The Ethernet LAN
## A **LAN** or **Local Area Network**is a computer network that spans a small area, often confined to a single room or building; however, they can be spread over a group of buildings and can even be connected to other LANs over any distance. 
## - Most modern computer networks use Ethernet as their networking protocol.
## - Ethernet is a CSMA/CD LAN protocol. To break it down:
### CS: Carrier Sense
### MA: Multiple Access
### CD: Collision Detection
## - Ethernet and Packets:
### Information in an Ethernet network is exchanged in the form of packets
### These packets are a grouping of information for transmission
### An Ethernet Packet is broken down into 8 parts:
#### 1. Preamble: An alternating pattern of 1's and 0's that is used for synchronization. 56 bits or 7 bytes in size
#### 2. Start frame delimiter: A binary 8-bit sequence that indicates the start of the frame
#### 3 & 4. Destination and Source MAC address: Every computer has either a NIC (Network Interface Card) or a network adapter with a unique MAC (Media Access Control) address, which is 6 bytes or 12 hex characters in length, associated with it.
#### 5. Length/type: Indicates the number of bytes in the data field when the value is less than 1500; if the number is greater than 1500, then it represents the type of data format, for example, IP or IPX. 
#### 6. Data: The data, often referred to as the payload, that is being transferred from the source to the destination and vice versa.
#### 7. Pad: A field used for bringing the total number of bytes up to 46, which is the minimum, with a maximum of 1500 bytes, if the data field is less than 46 bytes
#### 8. Frame check sequence: Error detection is performed for all characters from the destination MAC address (3) to the Pad field (7) using a 4-byte CRC (Cyclic Redundancy Check) value. If an error is detected, the system will attempt to retransmit the data.

## A Network Interface Card:
### All networked devices each have an electronic hardware interface to the LAN called a NIC (Network Interface Card), which has a unique MAC address, or an integrated network port
### MAC addresses are 6 bytes or 48 bits in length, which is displayed in 12 hexadecimal values. The first 6 of these values are used to indicate the vendor of the network interface, while the last 6 values are unique numbers assigned by said vendor to the NIC. This address provides the information that allows data to reach its destination within the LAN
### Here are the first 6 digits of MAC addresses for the given manufacturers:
#### Intel Corporation: 00-AA-00-B6-7A-57
#### Megahertz Corporation: 00-00-86
#### Cisco Systems, Inc.: 00-50-73
#### Apple Computer Inc.: 00-0A-27

## IP Addressing:
### IP addressing, also called dot decimal, provides a solution to worldwide addressing, as without knowing which LAN or even the country, city, or building it resides in, there would be no way to participate in worldwide communication. 
### An IP address is a unique 32 bit adddress that identifies which network a computer is located on and is divided into 4 8-bit sections in the format of A.B.C.D.
### The A.B.C.D. values are written as the decimal equivalent of the 8-bit binary value, which appear as decimal values from 0 to 255.
### IP addresses are issued depending on the class of the network, some of which are listed below:
#### Class A: Governments and other very large networks = 44.*.*.*
#### Class B: Midsize companies, universities, etc. = 128.123.*.*
#### Class C: Small networks = 192.168.1.*
#### Class D: Reserved for multicast groups = 224.*.*.*
### A private address is an IP address set aside for use in private intranets, which are internal networks that provide file and resource sharing. These private addresses are not valid for Internet use as they have been reserved; however, they can be used within a private LAN to create an IP network. Here are some examples of private addresses:
#### 10.0.0.0 
#### 172.16.0.0
#### 192.168.0.0
#### 10.255.255.255
#### 172.31.255.255
#### 192.168.255.255

# Home Networking:
## Wired vs. Wireless Networks:
### A wired network uses a system of cables and connectors to establish the network connections.
### Pros of Wired Networks:
#### Faster (than wireless) data transfer speeds within the LAN
#### Relatively inexpensive to set up in terms of material cost
#### The network is not susceptible to any kind of outside interference
### Cons of Wired Networks:
#### The cable connections behind the network typically require specialized tools
#### The physical cable installation is often labor-intensive 
### A wireless network uses radio signals to establish network connections. Examples are Wi-Fi and IEEE 802.11x
### Pros of wireless networks:
#### User mobility is improved due to the lack of wired connections
#### Installation of wireless networks is simple with the lack of cables
### Cons of wireless networks:
#### There are security concerns and issues, as wireless networks are susceptible to outside interference
#### Data transfer speeds within the LAN are often slower than wired networks
## Components of a network:
### Hub: Used to interconnect networking devices, with the drawback that it broadcasts the data it receives to all devices that are connected to its ports, and has been replaced by the network switch when it comes to most modern networks. 
### Switch: A device that can establish direct connections from the sender to the destination without having data traffic pass through other connected networking devices, making it the best choice for interconnecting network devices.
### Network Adapter: Both wired and wireless network adapters are available. In a desktop computer, network adapters are called the NIC (Network Interface Card), which is inserted into a PCI slot on the computer's motherboard
### PC card: An adapter that connects to a notebook computer and provides an RJ-45 jack for connecting to wired networks 
### Router: A networking device that is used to connect two or more networks, such as your LAN to the internet, using a single connection to your ISP (Internet Service Provider). Modern home networking routers also may contain a switch and a broadband modem
### Access Point: Is used to interconnect wireless devices and provide a connection to the wired LAN. Data transfer speeds for access points are dictated by the choice of wireless technology for the clients, but the device will support Wireless-N
## Steps to secure the home network:
### 1. Change default factory passwords
### 2. Change default service set identifier
### 3. Turn encryption on
### 4. Turn off the SSID broadcast
### 5. Enable MAC address filtering
### 6. Allow Network Address Translation (NAT)
### 7. Enable firewall protection






