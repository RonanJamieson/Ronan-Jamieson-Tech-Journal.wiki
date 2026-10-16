# Objectives:
* set up web01
* install and configure httpd
* Join web01 to AD domain

# Step 1 - Set up web01:
* Cable web01 to personal LAN and set Model to Intel E1000E

<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/45fe3e8b-6d68-4549-ad99-ca4f508f98de" />

* Power on VM and log in with user: champuser; password: Ch@mpl@1n!26 (default password from Canvas)
* Create a new sudo user with "sudo adduser username", with the username being your name (ronan) 
* Give this new user a password with "sudo passwd username" (ronan) (password: P@ssw0rd)
* Elevate this user to root with "sudo usermod -aG wheel username" (ronan)
* confirm this with "id username" (ronan)

<img width="397" height="29" alt="image" src="https://github.com/user-attachments/assets/38b85288-3ab1-420f-8301-00d0c4f8f4f5" />

* log out of champuser with "logout" and log back in with the new sudo user
* Next, use "sudo nmtui" to open the network manager, use arrow keys to navigate to "Edit connection", then turn IPv4 configuration to Manual and
set the IP to 10.0.5.10/24, the gateway to 10.0.5.2, and the DNS to 10.0.5.6. 
* Go back to the options page for nmtui and select "Set hostname" naming the device web01-yourname (ronan)
* Back in the command line, run "sudo nano /etc/ssh/sshd_config" and disable remote root SSH access by changing the "PermitRootLogin" flag to "no"

<img width="625" height="622" alt="image" src="https://github.com/user-attachments/assets/66dd7b3d-e2da-451b-b868-262f6fd061ec" />

* Press ctrl X to exit, and select Y to write the changes and restart sshd with "sudo systemctl restart sshd", then log out
* On ad02 in server manager go to the DNS tab on the left-side then right-click the ad02 server and select DNS Manager
* In ronan.local under Forward Lookup Zones right click the white and select "New Host" 

<img width="607" height="410" alt="image" src="https://github.com/user-attachments/assets/4bf2347d-45e1-4cdf-87f6-658e43f2862b" />

* Log in to web01 via SSH or PuTTY from AD02 with the hostname web01-yourname and your named sudo user
* run "sudo dnf install bind-utils" to have nslookup installed for Deliverable #1

# Step 2 - Running apache:
* run "sudo dnf update -y" to make sure your system is up to date (CAN BE SKIPPED)
* next run "sudo dnf install httpd -y" to install the httpd daemon 
* Add HTTP and HTTPS services to your firewall with the following commands
* sudo firewall-cmd --permanent --add-service=http
* sudo firewall-cmd --permanent --add-service=https
* sudo firewall-cmd --reload

<img width="475" height="94" alt="image" src="https://github.com/user-attachments/assets/2e620d93-07d2-4d2d-a863-3404b7ae9294" />

* Check that the services have been added with "sudo firewall-cmd --list-all"

<img width="338" height="212" alt="image" src="https://github.com/user-attachments/assets/cabacd5b-7a71-4d38-af65-47febf6b134a" />



