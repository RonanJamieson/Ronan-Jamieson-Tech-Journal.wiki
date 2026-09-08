# Step 1 - Prerequisite:
* Have lab01 completed, with WKS01 being able to ping champlain.edu
* In Proxmox, configure the network device for ad01 in the Hardware tab; set the bridge to personal LAN or class WAN?
* Start the ad01 VM and log in to the admin account with the default password seen on Canvas (Ch@mpl@1n!25), then change the password 
* Click the Internet icon in the bottom right and then click "Network and Internet settings"
* Click "Change adapter options" and then the correct adapter (Ethernet)
## Set the following:
* IP Address: 10.0.5.5
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* DNS: 10.0.5.2
* If this dialogue shows up, select Yes:

<img width="253" height="309" alt="image" src="https://github.com/user-attachments/assets/b438e554-53df-40e0-98a7-4b67e61990a3" />

* Set Time to UTC-5:00 EST?
* Set computer name to ad01-yourname (very important)
* Reboot the PC
* After the reboot, your Local Server Settings Screen should look like this:

# Step 2 - Check the networking:
* Open Command Prompt or PowerShell and check the following:
* Using 'whoami ', determine the pc name has changed 
* Ping google.com to confirm DNS is working properly

# Step 3 - Install the ADDS Role:
* Open Server Manager (should be pre-installed) and click Manage in the top right, selecting "Add Roles and Features"
* Leave everything default besides the following
* On the Server Roles tab, add "Active Directory Domain Services" by clicking the checkbox and then "Add Features" in the pop-up

<img width="572" height="408" alt="image" src="https://github.com/user-attachments/assets/7b90fc9c-87d8-49fc-b693-991fb3e66410" />

* Leave the default setting for everything besides the confirmation page, where you check "Restart the destination server automatically if required"

<img width="573" height="412" alt="image" src="https://github.com/user-attachments/assets/7de8610d-a836-4861-9990-d2dcceadcea1" />

* Click Yes on the pop-up, then click Install

* Step 4 - Promotion:
* Click the flag in the top right. You should see "Promote this server to a domain controller"; click it

<img width="939" height="592" alt="image" src="https://github.com/user-attachments/assets/862d97db-0134-43f4-b4ab-ba9fae378da3" />

* Select "Add a new forest" and then name the forest yourname.local, where yourname is your first name
* Enter a DSRM password, which is used for recovering the directory in case of error
* Allow default NetBIOS; it should be your first name in all caps
* Continue with default options

# Step 5 - DNS Error:











