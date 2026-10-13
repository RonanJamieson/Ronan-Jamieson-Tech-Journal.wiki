# Step 1 - Set up VM:
* Cable the device by going to its Hardware tab in Proxmox and editing the Network Device, setting the bridge to your LAN
* Power on the device and log in with the default passwords found on the canvas (Ch@mpl@1n!26 or Ch@mpl@1n!25)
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

* On AD02 create a new Global Security group in the Groups OU called Sales-Users (right-click groups --> new --> group --> select global and security and name it "Sales-Users") and add Alice. To open the domains file system go to the AD DS tab on the left, right click AD02 and then go to Active Directory Users and Computers

<img width="576" height="499" alt="image" src="https://github.com/user-attachments/assets/9e539acd-de31-45a9-b870-af88697ed1a8" />

<img width="482" height="314" alt="Screenshot 2026-10-12 200535" src="https://github.com/user-attachments/assets/94836f53-42e6-4058-8891-702843ecdf3b" />

<img width="349" height="309" alt="image" src="https://github.com/user-attachments/assets/2dae7bb6-f438-46cc-b42c-d8f0d2e7da42" />

<img width="409" height="369" alt="image" src="https://github.com/user-attachments/assets/978d06e8-0fe7-4615-b8e7-398709351ee7" />

* Back on Server Manager in the All Servers tab on the left use Add Roles and Feature on FS01, click through until server roles then add the File Server and File Server Resource Manager roles under the File and Storage Services drop-down.

<img width="636" height="451" alt="image" src="https://github.com/user-attachments/assets/254cd551-d88d-4ee0-a281-3fba650486a2" />

* On FS01 enter the command line by selecting option 15 in sconfig, then run the following command: netsh advfirewall firewall set rule group="Remote File Server Resources Manager Management" new enable=yes

<img width="886" height="140" alt="image" src="https://github.com/user-attachments/assets/2833c74a-1661-464d-bb55-509c1210cda1" />

* To test the command, click on the File and Storage Services tab on the left and in servers right-click on FS01 and then click File Server Resource Manager. It should open the following screen.

<img width="404" height="246" alt="image" src="https://github.com/user-attachments/assets/d8ec6134-8f9e-4dd4-a47b-bf71e28ee537" />

# Create a new share on FS01 using Server Manager
* In the File Storage Services Tab on the left, go to Shares then right-click in the white and create a new share. Select SMB Share - Quick for profile, select FS01 for Share location.

<img width="597" height="353" alt="image" src="https://github.com/user-attachments/assets/70c806ca-a711-423a-a9f0-ee0d23e9145f" />

* Name the share and give it a description, make note of the file path. 

<img width="618" height="333" alt="image" src="https://github.com/user-attachments/assets/00b976de-907e-4557-a946-314f77fa1c93" />

*In permission click customize permissions then go to the share tab at the top and click add

<img width="531" height="496" alt="image" src="https://github.com/user-attachments/assets/acc72f97-baf1-4dac-9443-0b49f7dc36bb" />

* Click select principle at the top and add the Sales-Users group and apply

<img width="609" height="237" alt="image" src="https://github.com/user-attachments/assets/f0e7c3fe-7b6c-424f-a086-ee5a4303f2b1" />

* Then click on the "Everyone access to the Share" and click Remove 

<img width="619" height="426" alt="image" src="https://github.com/user-attachments/assets/6a1ea460-1364-4a77-a36e-b28ae075af4c" />

* Click Apply

# Deliverable 5 - create a group policy mapping the S:\ drive to the \\FS01\Sales share for all users in the Sales-Users group:
* On AD02 type gpmc.msc next to windows logo to open Group Policy Management Console or in Server manager --> Tools in top-right --> Group Policy Management
* Right-click on SYS-255 and click "Create a GPO in this domain, and Link it here..." name the GPO MappingSales, once created click on it
* Once open, add the Sales-Users group and domain computers group to the security filtering in the scope tab and remove authenticated users

<img width="613" height="426" alt="image" src="https://github.com/user-attachments/assets/cf8ba0b0-49c0-4258-a3d2-90bf00df8480" />

* now right-click the GPO and click edit. Navigate to User Configuration --> Preferences --> Windows Settings > Drive Maps and click on Drive Maps to open this screen

<img width="639" height="460" alt="image" src="https://github.com/user-attachments/assets/1372a220-2ef0-425e-af95-b191297f7d32" />

* right-click in the center and select New --> Mapped Drive

<img width="478" height="427" alt="image" src="https://github.com/user-attachments/assets/1580c89a-ed92-4aff-82c5-82d29504f3c1" />

* For location, enter the UNC path, which is "\\fs01-firstname\Sales", set the Label As: "Sales", check "Reconnect" on, and under Drive Letter use the dropdown to select S. close the window and your screen should look as follows:

<img width="479" height="355" alt="image" src="https://github.com/user-attachments/assets/2429b7af-00e4-4722-8a78-dd6bface212d" />

* Back on Group Policy Management, in MappingSales click on the Delegation tab at the top and then click on Advanced then select Domain Computers and scroll down to "Apply Group Policy then click "Deny" and apply

<img width="617" height="498" alt="image" src="https://github.com/user-attachments/assets/883a474e-7aa6-4752-a8b8-6b524c82cd77" />

* Then on wks02 log into an admin account, ronan jamieson-adm for me, open cmd or powershell, and run "gpupdate /force" then restart the device
* Sources: [[Windows Documentation | https://learn.microsoft.com/en-us/answers/questions/638324/group-policy-access-denied-security-filtering]]

# How to check if it worked / Deliverable screenshots
* Log back into wks02 after restart as alice, who is a member of Sales-Users, and run gpresult /r to see if the group policy applied, then open File Explorer and the Sales (S:) drive should appear if the policy is working correctly 

* Screenshot for deliverable showing gpresult /r:

<img width="479" height="498" alt="image" src="https://github.com/user-attachments/assets/1092b980-7ccf-42bb-892c-c98fe15da1c9" />

* Screenshot for deliverable showing the Sales (S:) Drive:

<img width="637" height="473" alt="image" src="https://github.com/user-attachments/assets/68c1f03b-c0d3-4180-8998-8eb4a8863a96" />























