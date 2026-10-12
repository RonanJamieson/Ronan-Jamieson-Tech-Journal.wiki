# Prerequisite:
* Completed Week 06 Assessment
* **FS01 Requirements:**
* Set hostname to FS01-firstname
* Set the domain to yourname.local or fs01-firstname.firstname.local in FQDN (Fully Qualified Domain Name)
* Set Gateway (10.0.5.2 = fw02) and DNS (10.0.5.6 = ad02)
* Join the new server to AD domain after new OS is configured as the previous OS
* Connect to the new server from ad02 using RSAT and add File Services Role
* Create a security group

# Step 1 - Set up VM:
* Cable the device by going to its Hardware tab in Proxmox and editing the Network Device, setting the bridge to your LAN
* Power on the device and login with the default passwords found on canvas (Ch@mpl@1n!26 or Ch@mpl@1n!25)
* Select a new Admin password (P@ssw0rd)
* In sconfig (the screenshot below), select option 2 and change the device's name to fs01-yourname

<img width="556" height="419" alt="image" src="https://github.com/user-attachments/assets/361f11fa-d8e5-452d-8288-b81f8b77e5b1" />

* Select option 1 to join the AD domain, select D for Domain, type in the name of the domain (firstname.local), sign in with firstname-adm (specify authorized user)







