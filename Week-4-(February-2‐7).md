# Slide Notes:
## Modern networks have two types of address:
### MAC Addresses:
* Layer 2
* Burned into the NIC
* Used by NIC to "pick up" packets addressed to it
### IP Addresses:
* Layer 3
* Assigned by Network Admin
* It is the "Street address and Zipcode" that uniquely identifies a host on the network 

# Subnetting Video Notes:
An IP address is made up of two parts:

* A series of bits that identify the network that the device belongs to (Network ID)
* A series of bits that identify the device itself (Host ID)

Subnet Masks:
* To create a subnet mask, you need to "borrow" bits from the Host ID. These borrowed bits are considered the subnet mask, and the number of bits borrowed determines the number of subnets you can create. 

* The formula to do so is 2^N, where N is the number of bits. The remaining bits are still used for the Host ID, which is limited to 2^N, where N is the remaining bits. 

* You cannot use all 0s or all 1s in subnet masks, as all 1s is used as a broadcast address and all 0s is the subnet address. So let's say you were using 3 bits, that would only allow for 6 subnets, as two of the possible combinations aren't available. 

* You cannot have a host ID be all 1s, as that would make up the host address, so the highest number for a host ID always ends in a 1.

Slash Notation:
* The number of 1s used in the subnet mask its caculated by adding the number of bits in the network ID and the number of bits used in the subnet mask.





