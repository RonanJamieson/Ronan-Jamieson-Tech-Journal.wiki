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
* 