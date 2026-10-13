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

* Select option 1 to join the AD domain, select D for Domain, type in the name of the domain (firstname.local), and sign in with firstname lastname-adm (specify authorized user). Change the computer name if you haven't, then restart.

<img width="543" height="328" alt="image" src="https://github.com/user-attachments/assets/5af53472-dc54-43e9-bc3e-59815715b20f" />

* Select option 8 to change the network settings, DHCP will have assigned everything but the IP should be static, so select option 1 then D and set the IP to 10.0.5.8. You might have to re-enter the default gateway, It should look like this:

<img width="570" height="412" alt="image" src="https://github.com/user-attachments/assets/d3f5ec9b-b8f2-4e85-9bda-fcd50d0999df" />

* The configuration screen should look as follows:

<img width="550" height="375" alt="image" src="https://github.com/user-attachments/assets/c2a9efa1-6cbe-4027-996f-2a8c4c48d274" />

# Step 2: Using RSAT to manage FS01 via AD02
* Log into AD02 and in Server Manager on the dashboard click Add roles and features, click on the Features sidebar item and add RSAT (Remote Server Administrator Tools) by dropping down Remote Server Administrator tools, then Role Administrator tools, then File Services Tools and finally turn on File Server Resource Manager Tools

<img width="439" height="493" alt="image" src="https://github.com/user-attachments/assets/19083734-a9e9-4f99-b86f-4a7ac2f631ed" />

* Turn on (restart the destination server automatically if required and click install
* Back on the dashboard right-click on "All Servers" in the left sidebar and click Add Servers and add FS01 (type fs in the search bar and click find now, it should be there). It should appear here

<img width="828" height="280" alt="image" src="https://github.com/user-attachments/assets/bab75353-4ea5-4968-a0fd-059195356efb" />

* On AD02 create a new Global Security group in the Groups OU (right-click groups --> new --> group --> select global and security and name it
<img width="576" height="499" alt="image" src="https://github.com/user-attachments/assets/9e539acd-de31-45a9-b870-af88697ed1a8" />

<img width="482" height="314" alt="Screenshot 2026-10-12 200535" src="https://github.com/user-attachments/assets/94836f53-42e6-4058-8891-702843ecdf3b" />

<img width="349" height="309" alt="image" src="https://github.com/user-attachments/assets/2dae7bb6-f438-46cc-b42c-d8f0d2e7da42" />

<img width="409" height="369" alt="image" src="https://github.com/user-attachments/assets/978d06e8-0fe7-4615-b8e7-398709351ee7" />

<img width="636" height="451" alt="image" src="https://github.com/user-attachments/assets/254cd551-d88d-4ee0-a281-3fba650486a2" />

<img width="886" height="140" alt="image" src="https://github.com/user-attachments/assets/2833c74a-1661-464d-bb55-509c1210cda1" />

<img width="597" height="353" alt="image" src="https://github.com/user-attachments/assets/70c806ca-a711-423a-a9f0-ee0d23e9145f" />

<img width="618" height="333" alt="image" src="https://github.com/user-attachments/assets/00b976de-907e-4557-a946-314f77fa1c93" />


<img width="531" height="496" alt="image" src="https://github.com/user-attachments/assets/acc72f97-baf1-4dac-9443-0b49f7dc36bb" />

<img width="609" height="237" alt="image" src="https://github.com/user-attachments/assets/f0e7c3fe-7b6c-424f-a086-ee5a4303f2b1" />

<img width="619" height="426" alt="image" src="https://github.com/user-attachments/assets/6a1ea460-1364-4a77-a36e-b28ae075af4c" />

*click apply

* alice and bob password is P@ssw0rd!

# Deliverable 5:
* On AD02 type gpmc.msc next to windows logo to open Group Policy Management Console

















