# Subnetting for the campus example:
* The university is assigned 153.10.0.0/16 and needs to subnet into 4 networks
* West Campus needs 500 hosts, Central Campus needs 1,000 hosts, East Campus needs 500 hosts, and the Wireless network needs 1,600 hosts. 
* To decide how many network bits to use, we look for the mask with the least amount of total IPs that still fits the requirements of the network.
* Wireless network needs 1,600 IPs, /21 offers 2,046 usable IPs with the mask 255.255.248.0, which will be the subnet for the wireless network
* Central Campus needs 1,000 IPs; /22 offers 1,022 usable IPs with the mask 255.255.252.0, which will be the subnet for the wireless network
* West Campus needs 500 IPs;/23 offers 510 usable IPs with the mask 255.255.254.0, which will be the subnet for the wireless network
* East Campus needs 500 IPs;/23 offers 510 usable IPs with the mask 255.255.254.0, which will be the subnet for the wireless network
* An example of how their subnetting assignments could look is below.

* It's important to make sure the networks don't overlap, depending on the VLSM Table's new subnet increment column, as seen below
![alt](file:///Users/ronanjamieson/Desktop/Screenshot%202026-04-18%20at%202.31.47%E2%80%AFPM.png)
 
