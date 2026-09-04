# Step 1: Cable Firewall:
* Go to the Hardware tab in Proxmox
* Edit the first network device, setting its bridge to the appropriate WAN (Ex: SYS-255-02 WAN) and changing the model to Intel E1000e
* Edit the second network device, setting its bridge to the appropriate LAN (Ex: SYS-255-02-LAN-ronan.jamieson) and changing the model to Intel E1000e
* The following screenshot shows the changes I made to the first network bridge
<img width="766" height="618" alt="Screenshot 2026-09-04 171609" src="https://github.com/user-attachments/assets/9ae4edc7-9c68-4f54-b78b-02fb46a71439" />
* Record MAC addresses of the network devices for later

#Step 2: Assign interfaces
* Power on the VM 
* Say no to setting up VLANs now
* Enter the correct WAN interface (Ex: em0)
* Enter the correct LAN interface (Ex: em1)
* The screen should look like this:
<img width="892" height="490" alt="image" src="https://github.com/user-attachments/assets/394ee07e-ceaf-4b4a-85d8-8e8b1a0f87ba" />
* The screen should now look like this:
<img width="883" height="494" alt="image" src="https://github.com/user-attachments/assets/74d553b2-1789-466c-aae9-1536b63b40a7" />
* Press 1 
* Confirm the interfaces have the correct MAC addresses from earlier
* Re-fill the information from above and get back to the options screen

#Step 3: Set interface IP address
* Select 2 
* Select the WAN interface (should be 1)
* DO NOT configure the IPv4 address WAN interface via DHCP
* Enter your assigned WAN IP (On the network assignments sheet in Canvas, mine is 10.0.17.117 SHHHHHHH) 
* Enter the appropriate subnet bit count (Ex: 24)
* Enter the appropriate upstream gateway (Ex: 10.0.17.2)
* Set this gateway as the default gateway as well
* Say no to IPv6 unless you are using it
* DO NOT enable DHCP server on WAN
* DO NOT revert to HTTP as the webConfigurator protocol
* Once back to the options screen, select 2 again 
* Select the LAN interface (should be 2)
* DO NOT configure the IPv4 address LAN interface via DHCP
* Enter the LAN IPv4 address (10.0.5.2 for every student)
* Enter the appropriate subnet bit count (Ex: 24)
* Do not enter an upstream gateway (This is the gateway for the LAN)
* Say no to IPv6 unless you are using it
* DO NOT enable DHCP server on LAN
* DO NOT revert to HTTP as the webConfigurator protocol
* Your options screen should then look like this
<img width="881" height="491" alt="image" src="https://github.com/user-attachments/assets/d96b9668-5f4c-40a9-99ca-295efe04f30d" />
* Leave the VM on and move on to the Windows Client

# Windows Client - wks01
*









