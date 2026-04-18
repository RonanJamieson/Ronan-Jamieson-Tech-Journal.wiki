# Subnetting for the campus example:
* The university is assigned 153.10.0.0/16 and needs to subnet into 4 networks
* West Campus needs 500 hosts, Central Campus needs 1,000 hosts, East Campus needs 500 hosts, and the Wireless network needs 1,600 hosts. 
* To decide how many network bits to use, we look for the mask with the least amount of total IPs that still fits the requirements of the network.
* Wireless network needs 1,600 IPs, /21 offers 2,046 usable IPs with the mask 255.255.248.0, which will be the subnet for the wireless network
* Central Campus needs 1,000 IPs; /22 offers 1,022 usable IPs with the mask 255.255.252.0, which will be the subnet for the wireless network
* West Campus needs 500 IPs;/23 offers 510 usable IPs with the mask 255.255.254.0, which will be the subnet for the wireless network
* East Campus needs 500 IPs;/23 offers 510 usable IPs with the mask 255.255.254.0, which will be the subnet for the wireless network
* An example of how their subnetting assignments could look is below.

<img width="547" height="327" alt="Screenshot 2026-04-18 at 3 14 40 PM" src="https://github.com/user-attachments/assets/af5d0760-7e05-4d15-a517-0d7170c21908" />

* It's important to make sure the networks don't overlap, depending on the VLSM Table's new subnet increment column, as seen below.

 <img width="562" height="335" alt="Screenshot 2026-04-18 at 2 31 47 PM" src="https://github.com/user-attachments/assets/c4c334bd-86ae-4cc6-8c21-d5d9c0856984" />

* Now, to determine the valid host ranges, we first find the Network Address for each network by having all 0s in the host bits 
* Wireless Net: 153.104.8.0/21 
* Central Campus: 153.104.28.0/22 
* West Campus: 153.104.58.0/23
* East Campus 153.104.60.0/23

* When determining the valid Host IP range for a subnet its important to remember that there are two IPs that will always be invalid, those being all 0s in the Host ID, which refers to the subnet itself, or all 1s in the Host ID, as that is the broadcast Address. With that in mind, these are the valid host IP ranges for each network:
* Wireless Net: 153.104.8.1 to 153.104.15.254
* Central Campus: 153.104.28.1 to 153.104.31.254
* West Campus: 153.104.58.1 to 153.104.59.254
* East Campus 153.104.60.1 to 153.104.61.254

# Knowledge Test:
* What is the network address for 153.104.19.6/23 (255.255.254.0):
* With the /23 notation, only the last bit in the 3rd octet can be for the Host ID, so in this case, we set that bit to 0 and all bits in octet 4, leaving us with 153.104.18.0 for the network address.

#Private IPs and Modern Networks:
## IPv4 "Exhaustion."
* All IPv4 addresses have been assigned by IANA (Internet Assigned Numbers Authority) 
* Most organizations have their own limited Public IP addresses, or some from their ISP
* Organizations typically have more systems than Public IPs, so they must use Private IP ranges for internal systems
*Private IP ranges are not routable through the Internet; here are some example ranges:
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/24

# Champlain as an example:
* Champlain has 216.93.144.0/20, but lab subnets use 192.168.0.0/24, and the wireless and some other subnets use 172.16.0.0/12
* NAT (Network Address Translation) is used to "map" private to public IP addresses efficiently

# Subnet Design Example:
## Information:
* Central Campus requires 800 hosts
* East Campus requires 325 hosts
* West Campus requires 300 hosts
* East Lab requires 50 hosts
* West Lab requires 50 hosts
* The organization is using 172.16.0.0/12

## Subnetting the network:
* It's best to determine the CIDR (/X) notation based on the required hosts, starting with the largest network. The largest network is Central Campus, which requires 800 hosts, meaning /22 is going to the ideal subnet mask with 1022 possible hosts.
* So the central campus network will have the network address 172.16.0.0/22, making the first usable IP 172.16.0.1 and last useable IP 172.16.3.254 because /22 has a new network increment of x.x.4.0
* Moving onto the next network, which is East Campus, with 325 required hosts, making /23 the ideal subnet with 510 usable hosts. With Central Campus ending at 172.16.3.255 (broadcast address), the Network address for the East Campus network would be 172.16.4.0/23, with the first address being 172.16.4.1 and the last address 172.16.5.254 because its network increment is 2.0.
# Next is the West campus, which will also use /23 as it requires 300 hosts. The network address will start where the East campus ended, being 172.16.6.0/23. The first usable address is 172.16.6.1, and the last one is 172.16.7.254 because its network increment is 2.0. 
# After that, there's the East Lab, which requires 50 hosts, making /26 the ideal subnet mask with 62 usable hosts. The network will start where the last one ended, with the network address 172.16.8.0. The first usable Host IP is 172.16.8.1, and the last one is 172.16.8.62 because the increment is .64.
# Lastly, there is the West Lab, which also requires 50 hosts, so we will use /26 with its 62 usable hosts. This subnet will start where the last one ended, with the network address 172.168.8.64. The first usable IP is 172.168.8.65, and the last one is 172.168.8.126. 


