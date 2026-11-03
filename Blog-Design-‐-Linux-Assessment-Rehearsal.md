# Step 1 - Set up VM:
* Cable web01 to personal LAN and set Model to Intel E1000E

<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/45fe3e8b-6d68-4549-ad99-ca4f508f98de" />

* Power on VM and log in with user: champuser; password: Ch@mpl@1n!26 (default password from Canvas)
* Create a new sudo user with "sudo adduser username", with the username being your name (ronan) 
* Give this new user a password with "sudo passwd username" (ronan) (password: P@ssw0rd)
* Elevate this user to root with "sudo usermod -aG wheel username" (ronan)
* Confirm this with "id username" (ronan)

<img width="397" height="29" alt="image" src="https://github.com/user-attachments/assets/38b85288-3ab1-420f-8301-00d0c4f8f4f5" />

* log out of champuser with "logout" and log back in with the new sudo user
* Next, use "sudo nmtui" to open the network manager, use the arrow keys to navigate to "Edit connection", then turn IPv4 configuration to Manual and
set the IP to 10.0.5.10/24, the gateway to 10.0.5.2, and the DNS to 10.0.5.6. 
* Go back to the options page for nmtui and select "Set hostname" naming the device web01-yourname (ronan)
* Back in the command line, run "sudo nano /etc/ssh/sshd_config" and disable remote root SSH access by changing the "PermitRootLogin" flag to "no"

<img width="625" height="622" alt="image" src="https://github.com/user-attachments/assets/66dd7b3d-e2da-451b-b868-262f6fd061ec" />

* Press ctrl X to exit, and select Y to write the changes and restart sshd with "sudo systemctl restart sshd", then log out
* On ad02 in Server Manager, go to the DNS tab on the left-side, then right-click the ad02 server and select DNS Manager
* In ronan.local, under Forward Lookup Zones, right-click the white space and select "New Host" 

<img width="607" height="410" alt="image" src="https://github.com/user-attachments/assets/4bf2347d-45e1-4cdf-87f6-658e43f2862b" />

* Log in to web01 via SSH or PuTTY from AD02 with the hostname web01-yourname and your named sudo user
* Run: "sudo dnf install bind-utils" to have nslookup installed for Deliverable #1

# Step 2 - Firewall setup:
* Run: "sudo dnf install httpd -y" to install the httpd daemon 
* Add HTTP and HTTPS services to your firewall with the following commands
* sudo firewall-cmd --permanent --add-service=http
* sudo firewall-cmd --permanent --add-service=https
* sudo firewall-cmd --reload

<img width="475" height="94" alt="image" src="https://github.com/user-attachments/assets/2e620d93-07d2-4d2d-a863-3404b7ae9294" />

* Check that the services have been added with "sudo firewall-cmd --list-all"

<img width="338" height="212" alt="image" src="https://github.com/user-attachments/assets/cabacd5b-7a71-4d38-af65-47febf6b134a" />

* Next run "systemctl start httpd"

# Step 3 - Installing PHP: 
* Run: sudo dnf -y install epel-release && dnf -y update
* Run: "PHP -v" and make sure it says 8.0.30; **if it is 8.2 or 8.3, then change the Remi repo release to 10 and the MediaWiki release to 1.44.0**
* Run: sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-9.rpm 
* Run: sudo dnf install -y dnf php84-php-fpm php84-php-intl php84-php-mbstring php84-php-apcu php84-php-curl php84-php-mysql php84-php-xml
* Enable PHP with: sudo systemctl enable --now php84-php-fpm.service

# Step 4 - Installing MariaDB:
* Run: sudo dnf install mariadb-server
* Run: sudo systemctl enable --now mariadb
* Run: sudo mysql_secure_installation
* Then: press Enter when prompted about the root password, press n for unix_socket, press y to change the root password, press y to remove anonymous users, press n to disable root login, press y to remove test, press y to reload privileges 
* Log into MariaDB with: mysql -u root -p
* In the MariaDB console, run: create database mediawiki;
* next: create user 'mediawiki'@'localhost' identified by 'nchauhan11';
* Then: grant all privileges on mediawiki.* to 'mediawiki'@'localhost';
* And: flush privileges;

# Step 5 - Installing MediaWiki:
* Exit the MariaDB console with ctrl + D
* Run: "PHP -v" and make sure it says 8.0.30; **if it is 8.2 or 8.3, then change the Remi repo release to 10 and the MediaWiki release to 1.44.0**
* run: sudo dnf install wget -y
* run: cd /var/www/
* run: sudo wget https://releases.wikimedia.org/mediawiki/1.38/mediawiki-1.38.0.zip
* run: sudo unzip mediawiki-1.38.0.zip
* run: sudo mv mediawiki-1.38.0/* html/
* run: sudo chown -R apache:apache /var/www/html
* run: sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html(/.*)?"
* run: sudo restorecon -Rv /var/www/html
* run: sudo systemctl enable --now httpd
* Now, open a browser to: http://your_ip (10.0.5.10)

# Step 6 - Setting up Mediawiki:
* [[ do the rest | https://docs.rockylinux.org/10/guides/cms/mediawiki/]]




