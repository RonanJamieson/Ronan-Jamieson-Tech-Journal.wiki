# Tech Journal Deliverable - Explore Active Directory and DNS, and a number of related tech/terms.
## Active Directory:
## DNS

## Terms



# Step 1 - Prerequisite:
* Have lab01 completed, with WKS01 being able to ping champlain.edu
* In Proxmox, configure the network device for ad01 in the Hardware tab; set the bridge to personal LAN or class WAN?
* Start the ad01 VM and log in to the admin account with the default password seen on Canvas (Ch@mpl@1n!25), then change the password 
* Click the Internet icon in the bottom right and then click "Network and Internet settings"
* Click "Change adapter options," then the correct adapter (Ethernet), and finally IPv4 properties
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
* Using 'whoami', determine the pc name has changed 
* Ping google.com to confirm DNS is working properly

# Step 3 - Install the ADDS Role:
* Open Server Manager (should be pre-installed) and click Manage in the top right, selecting "Add Roles and Features"
* Leave everything default besides the following
* On the Server Roles tab, add "Active Directory Domain Services" by clicking the checkbox and then "Add Features" in the pop-up

<img width="572" height="408" alt="image" src="https://github.com/user-attachments/assets/7b90fc9c-87d8-49fc-b693-991fb3e66410" />

* Leave the default setting for everything besides the confirmation page, where you check "Restart the destination server automatically if required"

<img width="573" height="412" alt="image" src="https://github.com/user-attachments/assets/7de8610d-a836-4861-9990-d2dcceadcea1" />

* Click Yes on the pop-up, then click Install

# Step 4 - Promotion:
* Click the flag in the top right. You should see "Promote this server to a domain controller"; click it

<img width="939" height="592" alt="image" src="https://github.com/user-attachments/assets/862d97db-0134-43f4-b4ab-ba9fae378da3" />

* Select "Add a new forest" and then name the forest yourname.local, where yourname is your first name
* Enter a DSRM password, which is used for recovering the directory in case of error
* Allow default NetBIOS; it should be your first name in all caps
* Continue with default options

# Step 5 - DNS Error:
* When logging back in, you should be logging in as the Domain Administrator with credentials in Active Directory. The important difference between this and a Local Administrator is that Domain Admins have power over everything within an AD domain, while Local Admins have power over everything within a singular installed OS. 
* After the reboot, the DNS server will now point to 127.0.0.1, which is the local loopback adapter for ad01, ie it points to itself, and DNS queries not handled locally are forwarded to fw01, which forwards to its DNS server.

## Add a DNS record:
* Click the DNS tab on the left sidebar and then right-click on your server, navigating to the DNS Manager:

<img width="461" height="373" alt="image" src="https://github.com/user-attachments/assets/f124e9e7-38a6-4208-a624-72e053a6ae9e" />

* Expand the trees in the left sidebar, opening ad01-ronan.ronan.local --> Forward Lookup Zones --> ronan.local 
* Confirm you have an entry for ad01.yourname
* Right-click yourname.local and click 'New Host"

<img width="551" height="381" alt="image" src="https://github.com/user-attachments/assets/21dfd7fc-f32c-4b6a-9fe0-43831b16f906" />

## Enter the following values:
* Host: fw01-yourname (first name)
* FQDN: fw01-yourname.yourname.local.
* IP Address: 10.0.5.2
* Create an associated pointer record (PTR)
* It should look as follows:

<img width="409" height="378" alt="image" src="https://github.com/user-attachments/assets/00250bd8-39a9-4cd0-a407-0927b4599f72" />

* As the warning regarding PTR indicates, we will need to create a reverse lookup zone

## Reverse DNS:
* Right-click "Reverse Lookup Zones" in DNS Manager and click "New Zone"

<img width="552" height="387" alt="image" src="https://github.com/user-attachments/assets/7880e42b-c8aa-4080-8fa0-0a13795cc01b" />

* Leave everything default until the Network ID, which should be set to 10.0.5.x

<img width="362" height="288" alt="image" src="https://github.com/user-attachments/assets/974338fa-c88a-4128-9945-c0c299214736" />

* Finish the New Zone Wizard and then go back to yourname.local 
* right click on ad01-yourname and go to properties
* Uncheck "Update associated pointer (PTR) record", apply the change, then recheck it, applying the change again
* Repeat this process for fw01 and click the refresh view button in the toolbar above
* Now your reverse lookup zone should have entries for fw01 and ad01:

<img width="552" height="387" alt="image" src="https://github.com/user-attachments/assets/2bf910f4-8e29-46c3-9aee-db476b1ce5ea" />

# Step 6 - Create Named Domain Users on ad01:
* Click on AD DS in the left sidebar of Server Manager, right-click the server, and go to "Active Directory Users and Computers"

<img width="557" height="397" alt="image" src="https://github.com/user-attachments/assets/406c954f-db3b-47ac-a74b-ca01456ee888" />

* Open the yourname.local tree and right-click on the Users folder, then go to New and then User
## Set the following values
* First name: yourfirstname
* Last name: yourfirstname
* Full name: firstname lastname (adm)
* User logon name: firstname.lastname-adm (all lowercase)

<img width="321" height="280" alt="image" src="https://github.com/user-attachments/assets/fed096eb-a20f-4f3c-9a69-d3778723926d" />

* Set a password, uncheck "User must change password at next logon," and check "Password never expires"
* Add this new user to the Domain Admins group by right-clicking on it and clicking "Add to a group..." and then typing in "Domain Admins" and clicking "Check Names"

<img width="551" height="390" alt="image" src="https://github.com/user-attachments/assets/b11c53cf-ee32-41d3-a403-938659a1de76" />

* Create an additional user; this one being a non-privileged account, meaning skip the (adm) addition and adding them to the Domain Admins group, but follow all other steps

# Step 7 - Preparing wks01 to join yourname.local
* Set wks01 DNS to 10.0.5.5 (ad01s address) by clicking the Internet icon in the bottom right, then click "Network and Internet settings," followed by "Change adapter options," the correct adapter (Ethernet), and then IPv4 properties

<img width="723" height="431" alt="image" src="https://github.com/user-attachments/assets/23bab474-fdbb-42bc-a595-3b59d4dcd5cd" />

## Test the following commands and confirm they appear and behave the same as in the screenshot preceding them:
* hostname
* whoami
* ping fw01-yourname
* nslookup 10.0.5.2
* nslookup fw01-yourname.yourname.local
* ping fw01-yourname.yourname.local
* ping the domain itself (yourname.local)

<img width="490" height="555" alt="image" src="https://github.com/user-attachments/assets/8c833df5-f302-4eb8-b2d2-33f306076661" />

* Rename the wks01 pc to wks01-yourname (firstname) by opening control pannel --> System and Security --> System, this will open the settings app, scroll till you see "rename this PC (advanced), change the computer name to wks01-yourname and change the computers domain to yourname, this should create a prompt for an admin password as seen below which will be the Domain Administrator you created earlier. 

<img width="939" height="593" alt="image" src="https://github.com/user-attachments/assets/75cfa398-aba6-47e0-a206-0ed13f76d1e6" />

* Restart wks01; it should now be part of the domain

















