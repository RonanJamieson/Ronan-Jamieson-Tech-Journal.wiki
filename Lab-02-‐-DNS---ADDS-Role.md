# Step 1:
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

# Step 2 Check the networking:
* Open command or powershell and check the following:
* using 'whoami' determine the pc name has changed 
* ping google.com to confirm DNS is working properly

# Step 3 Install the ADDS Role:
* Open Server Manager (should be pre-installed) and click Manage in the top right, selecting "Add Roles and Features"
* Leave everything default besides the following
* Blah Blah

(picture)

* Blah Blah

(picture)

* Blah Blah

(picture)

* Blah Blah

(picture)

* Blah Blah

(picture)

* Blah Blah

(picture)

* Blah Blah



