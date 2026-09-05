# Week 1 Architecture:

<img width="659" height="570" alt="image" src="https://github.com/user-attachments/assets/a4210726-1bdd-43da-ab5d-c35159b70823" />

# Step 1: Cable Firewall
* Go to the Hardware tab in Proxmox
* Edit the first network device, setting its bridge to the appropriate WAN (Ex: SYS-255-02 WAN) and changing the model to Intel E1000e
* Edit the second network device, setting its bridge to the appropriate LAN (Ex: SYS-255-02-LAN-ronan.jamieson) and changing the model to Intel E1000e
* The following screenshot shows the changes I made to the first network bridge

<img width="766" height="618" alt="Screenshot 2026-09-04 171609" src="https://github.com/user-attachments/assets/9ae4edc7-9c68-4f54-b78b-02fb46a71439" />

* Record MAC addresses of the network devices for later

# Step 2: Assign interfaces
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

# Step 3: Set interface IP address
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
* Your options screen should then look like this:

<img width="881" height="491" alt="image" src="https://github.com/user-attachments/assets/d96b9668-5f4c-40a9-99ca-295efe04f30d" />

* Leave the VM on and move on to the Windows Client

# Step 4: Configure Windows Client - wks01
* Go to the hardware tab in Proxmox
* Edit the bridge to be your LAN segment:

<img width="608" height="384" alt="image" src="https://github.com/user-attachments/assets/f87a73ec-40ba-4ddf-9977-7fc7f62b2072" />

* Power on the VM
* Select language
* Set a password for the Admin account: (IH@teTh1s!)
* Unlock the device (use the little arrow and then 3 squares for ctrl + alt + del):

<img width="223" height="302" alt="image" src="https://github.com/user-attachments/assets/fc3aef65-0d59-41ec-ab63-36f433ce66e8" />

* Ignore Server Manager

## Setting the hostname/computer name:
* Open File Explorer and right-click on "This PC"
* Click Properties 
* Rename the PC
* Type: wks01-yourfirstname (Put your actual first name dummy)
* Restart the PC
* Ignore server manager seriously 

## Adding a new Local Admin account on the host with your new hostname
* Type "lusrmgr.msc" in the search bar 
* Go to Users and right-click the empty space under the current user list in the middle column
* Create a New User
* Enter username: firstname.lastname-loc (Don't forget to actually put your name)
* Enter full name: same as username
* Enter description: New Local Admin Acct
* Set a password for the New Local Admin Account (IH@teTh1s!)
* Turn off "User must change password at next logon"
* Turn on "Password never expires"
* Create the new user and close the New User window

## Add your New Local Admin Account to the Administrators group:
### Method 1:
* Go to the "Groups" tab in the left column
* Double-click Administrators or right-click --> Properties
* Click "Add" and type in the object name as the username of your new local admin account
* Click "Check Names" and then press ok, then ok again
* Log out and log back in
### Method 2:
* Double-click or right-click --> Properties on your new local admin account
* Go to the "Member Of" tab
* Click "Add"
* Type in "Administrators" and click "Check Names"
* Press Ok then Ok 
* Log out and log back in

## Step 5: Set the correct network configuration
* Open Command Prompt or whatever
* Run: "whoami" and "hostname"
* Output should look like this:

<img width="313" height="174" alt="image" src="https://github.com/user-attachments/assets/89bf0886-00e2-4506-a892-056383bf1dc9" />

* Open "ncpa.cpl" or Settings --> network and internet --> change adapter options
* Right-click on the network adapter (Ethernet) --> Properties
* Double-click on "Internet Protocol Version 4 (TCP/IPv4)
* Click "Use the following IP address"
* Enter the appropriate IP address (10.0.5.100) 
* Enter the appropriate Subnet mask (255.255.255.0)
* Enter the appropriate Default gateway (10.0.5.2)
* Enter the appropriate DNS Server (10.0.5.2)
* The screen should look like this:

<img width="637" height="485" alt="image" src="https://github.com/user-attachments/assets/bff020a6-25bc-435d-aecd-044c1a93d9f5" />

## Step 6: fw01 gui configuration
* Open a web browser (it's Edge, unfortunately)
* Click away the evil pop-ups
* Go to 10.0.5.2 and bypass the warnings
* Enter "admin" for the username and use the default password (pfsense) on Canvas for the first login
* Click Next until it reaches the "General Information" Step
* Change the hostname to the appropriate hostname (fw1-yourfirstname) 
* Change the domain to the appropriate domain (yourfirstname.local)
* Primary DNS: 8.8.8.8
* Secondary DNS: 1.1.1.1 (Why?)
* Leave override DNS checked
* Click "Next" past the "Time Server Information" step
* On the "Configure WAN Interface" step, uncheck "Block private networks from entering via WAN"
* Click "Next" past the Configure LAN Interface
* Set a new root password (IH@teTh1s!)
* Reload pfSense
* Click the "Services" drop-down on the top bar and then go to "DNS Forwarder"
* Enable DNS Forwarder
* Scroll down and save
* Open a command prompt or whatever and run ipconfig /flushdns
* The Windows VM should now have working internet. If it does not, restart the PC and test again. 

# 3 tech terms from the lab that I researched further:

## What did the "override the DNS server on PPP/WAN" setting do?
* The setting, when left on as we had it, will accept DNS server addresses provided by the ISP
* When turned off, if a dynamic WAN is present, the system will not use the server provided by the ISP and will only use the servers specified manually. This can be useful when: 
** Using openDNS servers for access control 
** Google public DNS when dealing with "flaky" ISP DNS servers
* Source: https://pfsense-docs.netlify.app/config/general-setup
* Question: Did we leave it on to allow the DNS Forwarder to use DNS servers obtained automatically from an ISP?

## What is a DNS Forwarder, and what does it do?
* DNS forwarding is the process in which particular sets of DNS queries are handled by a specified server as opposed to being handled by the server initially contacted by the client. Typically, all DNS servers that are responsible for address resolution within a network are configured to forward address requests that are outside the network to a dedicated forwarder
* source: https://www.digicert.com/blog/understanding-dns-forwarding
* DNS Forwarder (in pfSense): A software that utilizes the dnsmasq daemon, a caching DNS forwarder, that can only act in a forwarding role, meaning it cannot act as a resolver. The forwarder uses the DNS Servers configured at System> General Setup, as well as those obtained automatically from an ISP for dynamically configured WAN interfaces.
* Source: https://docs.netgate.com/pfsense/en/latest/services/dns/forwarder.html

## A deeper dive into "The Root":
* Any hierarchy can have a "root" that represents a source of authority or a first point of reference when exploring that hierarchy
* The "root" as it appears in DNS serves both purposes and is integral to the internet since it directs every DNS query to the next correct authority.
* The DNS root represents the top level of hierarchical authority, with every resolving name server knowing how to reach the root name server
* Sources:
** https://blog.apnic.net/2016/02/19/ip-addressing-wheres-the-root/
** [[DNS Video | https://www.youtube.com/watch?v=72snZctFFtA&time_continue=0&source_ve_path=MjM4NTE&embeds_referring_euri=https%3A%2F%2Fchamplain.instructure.com%2Fcourses%2F2682728%2Fquizzes%2F9636325]]























