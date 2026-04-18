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

* It's important to make sure the networks don't overlap, depending on the VLSM Table's new subnet increment column, as seen below

 <img width="562" height="335" alt="Screenshot 2026-04-18 at 2 31 47 PM" src="https://github.com/user-attachments/assets/c4c334bd-86ae-4cc6-8c21-d5d9c0856984" />

