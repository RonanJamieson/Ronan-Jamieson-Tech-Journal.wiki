# Network Topologies
## Common Types of Networks:
* WAN (Wide Area Network)
* LAN (Local Area Network)
* MAN (Metropolitan Area Network)
* PAN (Personal Area Network) 

## Types of Networks in order of size/range:
* Nanoscale
* Near-field (NFC)
* Body (BAN)
* Personal (PAN)
* Near-me (NAN)
* Local (LAN
* Campus (CAN)
* Metropolitan (MAN)
* Regional (RAN)
* Wide (WAN) 

## Local Area Networks (primary focus of this class):
* A LAN is a computer network that interconnects computers within a limited area, such as a residence, school, laboratory, university campus, or office building
### The two most common technologies that are used on modern LANS are:
* Ethernet: Protocol and standards used for "wired" communication
* Wi-Fi: Protocol and standards used for "wireless" communications

## Wired LAN Topologies: The topology is the network architecture used to interconnect the networking equipment 
### Bus Topology: Common in original Ethernet networks that used coaxial cable, which strings one device to the next 
* Pros:
1. Simple
2. Uses less cabling
* Cons:
1. A break in a cable caused the whole network to go down

### Ring Topology: Not commonly used on traditional LANs, with it mainly being found in factories and other specialized networks
* Pros:
1. Every system gets its turn
2. Its predictable with no collisions and predictable
* Cons:
1. Many systems are often idle, so it can be inefficient on "bursty" nets

### Mesh Topology: Network devices are heavily interconnected
* Pros:
1. Highly Redundant Paths
2. Fault Tolerant: Network stays up if a cable fails 
* Cons:
1. Complicated and expensive cabling
2. Does not scale well for larger networks

### Star Tolology: Very common in modern LANS
* Pros:
1. Cable breaks only affect the node they connect to
2. Node does not have to share the cable to the central device
* Cons:
1. Uses lots of cabling
2. If the central device fails, the network is down 

### Star-Mesh Hybrid Topology:
* In the modern Enterprise Network, we see a Star-Mesh Hybrid
* Balance of efficiency and redundancy
* Star is used to connect user devices
* But backbone devices are meshed

# Intro to Network Addressing:
## The MAC Address:
* Networked devices have an electronic hardware interface to the LAN called a Network Interface Card (NIC), which contains a unique network address called the MAC address
* The MAC address is 6 bytes (48 bits) in length and is displayed in 12 hexadecimal digits
## Hexadecimal Refresher:
* Hexadecimal is Base 16, which uses 16 digits (0-9) for the first 10 and then A-F for the remaining 6 
* An 8-bit byte is frequently shown as a pair of hexadecimal digits

## MAC Addresses:
* A MAC address is really just a string of 48 1's and 0's that is a total of 6 bytes in length and can be displayed in 12 hexadecimal digits
* The first 6 hexadecimal codes are used to indicate the vendor of the network interface
* The last 6 hexadecimal values are unique numbers assigned by the vendor
* It provides the information that allows data to reach its destination in the LAN
## Company ID (OUI) / Vendor Serial number:
* Intel Corporation: 00-AA-00-B6-7A-57
* Megahertz Corporation: 00-00-86
* Cisco Systems, Inc.: 00-50-73
* Apple Computer Inc.: 00-0A-27

## IP Addressing:
* The MAC address provides the physical address for the NIC, but there's no information as to the network location 










