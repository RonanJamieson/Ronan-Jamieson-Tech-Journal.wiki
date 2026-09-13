# Step 1: Network Configuration
* Make sure you have a backup of the dhcp01 VM
* Before booting, go to the Hardware tab of the VM in Proxmox and change the Network device to the appropriate network, that being your personal LAN
* Once the LAN is running, log in using the default passwords on Canvas (champuser, Ch@mpl@1n!26)
* After logging in, run the command "sudo nmtui" to open up the network manager TUI, using arrow keys and Enter to navigate
* Select the option "Edit a connection," then under Ethernet, select the wired connection
* Move down to IPv4 Configuration and change "automatic" to "manual," then select "show"
* Set the following configurations:
* Address to 10.0.5.3 with a netmask of /24 
* Gateway to 10.0.5.2
* DNS to 10.0.5.5
* Search domain to "yourname.local" (ronan.local)
* The nmtui should look as follows:

<img width="509" height="418" alt="image" src="https://github.com/user-attachments/assets/e448de5e-f09d-4fab-a029-cf3f46c024a2" />

* After making these configurations, go back to the options page and select "set system hostname"

<img width="231" height="223" alt="image" src="https://github.com/user-attachments/assets/1c6d34ae-65c2-4388-944d-4d27bd09b1d8" />

* set the Hostname to dhcp01-yourname (dhcp01-ronan)
* Exit nmtui

# Step 2: Add a privileged user:
* Create a new user with "sudo adduser yourname" (sudo adduser ronan)
* Set the user's password with "sudo passwd username" (sudo passwd ronan)
* Give this new user admin privileges with "sudo usermod -aG wheel username" (sudo usermod -aG wheel ronan)
* Check that this was successful with "id username" (id ronan), which should look like this:

<img width="567" height="139" alt="image" src="https://github.com/user-attachments/assets/5eba7dfc-2bdc-4ab4-b56d-2585129a5580" />

* Log out with "exit" or ctrl d
* Log back in with your new user. At this point, the hostname and username should be changed to fit your name

## Network Test:
* This is for Deliverable 1, which requires you to be logged into your new account and ping google.com, your ad01 (10.0.5.5), and your fw01 (10.0.5.2)
* Use ping -c1 followed by the target for each address

<img width="575" height="276" alt="image" src="https://github.com/user-attachments/assets/d41892c1-4c65-4a63-bf00-95d10c24bafb" />

# DNS configuration:
* 
