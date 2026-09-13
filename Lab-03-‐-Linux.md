# Step 1: Network Configuration
* Make sure you have a backup of the dhcp01 VM
* Before booting, go to the Hardware tab of the VM in Proxmox and change the Network device to the appropriate network, that being your personal LAN
* Once the LAN is running, log in using the default passwords on Canvas (champuser, Ch@mpl@1n!26)
* After logging in, run the command "sudo nmtui" to open up the network manager TUI, using arrow keys and Enter to navigate
* Select the option "Edit a connection," then under Ethernet, select the wired connection
* Move down to IPv4 Configuration and change "automatic" to "manual," then select "show"
## Set the following configurations:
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
* Log in to ad01
* In Server Manager, click the DNS tab on the left sidebar and right-click your server, navigating to the DNS Manager like Step 4 in Lab 02
* Expand the trees in the left sidebar, opening ad01-firstname.firstname.local --> Forward Lookup Zones --> firstname.local
* Right-click firstname.local and click "New Host"
## Enter the following values
* Host: dhcp01-ronan
* IP address: 10.0.5.3
* Create an associated pointer record (PTR)
* It should look as follows:

<img width="581" height="407" alt="image" src="https://github.com/user-attachments/assets/b518b209-57ca-4681-a740-20fddb416d5e" />

* A Reverse Lookup Zone should also be automatically created; this can be found in the reverse lookup folder, as can be seen in the following screenshot:

<img width="584" height="407" alt="image" src="https://github.com/user-attachments/assets/1a7eac86-e89e-45fa-bd99-c2d1fbffa440" />

* For Deliverable 2, log into wks01 and ping dhcp01's hostname using "ping -n 1 dhcp01-yourname" (ping -n 1 dhcp01-ronan)

<img width="564" height="254" alt="image" src="https://github.com/user-attachments/assets/a9593866-ffb2-4779-b288-cf4f478a5f5c" />

# Step 3 - Remote Access from ad01:
* It is common for SYS Admins to manage Linux systems like dhcp01 via SSH (Secure Shell); a common method on Windows 10 is to use the SSH client however, many use PuTTY, an application that can be optionally installed.
* In my case, I used the SSH client, which I logged into by running PowerShell as an administrator and using the command "ssh yourname@dhcp01-yourname" (ssh ronan@dhcp01-ronan), saying "yes" to creating the fingerprint, and typing in the password I created earlier. The following screenshot shows the successful start of the SSH session. 

<img width="494" height="199" alt="image" src="https://github.com/user-attachments/assets/cff46e28-f4e7-459b-9d5f-77f364d17e56" />

# Step 4 - Navigating Linux and using Sudo
* The command "pwd" shows the present working directory. 

<img width="175" height="29" alt="image" src="https://github.com/user-attachments/assets/3e445d56-7817-4f18-a281-c677b2815df2" />

* The command "cd" changes the directory; "cd /home" goes to the home directory; "cd .." will navigate up to the RELATIVE directory

Use case 1:
<img width="205" height="18" alt="image" src="https://github.com/user-attachments/assets/f6325ddc-d4f5-41d8-9709-a0b9e9f53753" />

Use case 2:
<img width="690" height="50" alt="image" src="https://github.com/user-attachments/assets/22c4df91-3d60-45d6-bd54-58f946927f66" />

* The command "ls" will list the contents of the current directory; in the first use case, it will list the folders in the home directory; there should be one per user. The second use case uses "ls -l" to provide a long listing for files and directories

Use case 1:
<img width="209" height="44" alt="image" src="https://github.com/user-attachments/assets/63e611e1-77be-4a5d-a6a1-8444e1f4cef2" />

Use case 2:
<img width="394" height="287" alt="image" src="https://github.com/user-attachments/assets/82d40eff-9ed9-4d3c-9cc2-9140250518f8" />

* The command "man" will provide a manual page for whatever follows; using "man hier" will open the manual page indicating what each directory in the file hierarchy is used for. If "man hier" does not work, the OS may not have the manual package installed. To fix this, run "sudo dnf install man-pages"

<img width="756" height="397" alt="image" src="https://github.com/user-attachments/assets/a600c4bf-7de4-46f1-a624-46d7a4114972" />

* The "tilde" (~) will shortcut to the home directory; the following screenshot shows me using cd ~ and pwd to confirm I am in the home directory

<img width="194" height="55" alt="image" src="https://github.com/user-attachments/assets/9ff87ff5-f2db-48ed-af8c-1b8f63f6efc0" />

* The "sudo" command will temporarily elevate privileges for the single command it is present in before dropping back down to regular permissions; it will likely ask for a password. To have elevated privileges for an extended duration, use "sudo -i", which will set the user to root until "exit" is used to leave this state.

<img width="257" height="179" alt="image" src="https://github.com/user-attachments/assets/7740eb71-433c-4073-b2f7-1433f0a1f414" />

* The "groups" command will list the group the current user is a part of; "group username" will show the groups a specific user is a part of

<img width="275" height="50" alt="image" src="https://github.com/user-attachments/assets/e64861e1-c289-4eb4-92fd-bb8a1f4c308d" />

* The "history" command can be used to see what commands have recently been used. "history | head -n 10" will show the last 10 commands recorded in the history file

<img width="324" height="161" alt="image" src="https://github.com/user-attachments/assets/9b331535-f5a9-4199-988b-c76ef3f574e9" />

## Using this knowledge
* Create and navigate to a directory called sys255 in your home directory by running "mkdir sys255", "cd sys255", "pwd sys255"

<img width="241" height="64" alt="image" src="https://github.com/user-attachments/assets/2ec63ae1-f1c3-42c0-9ad8-2820dac9bd04" />

* Try installing the "tree" package with "yum install tree"; this shouldn't work without elevated privileges. Repeat with sudo before the command

<img width="756" height="482" alt="image" src="https://github.com/user-attachments/assets/5942602c-c40b-4407-b81d-904916b8fbf5" />

## Hidden Files:
* Hidden files will start with a period and can be listed with ls -la
* Go to the sys255 directory and run ls ~, then ls -la ~

<img width="362" height="167" alt="image" src="https://github.com/user-attachments/assets/12a65e57-c2f2-4d09-8dc0-9253042e1b2e" />

* to view .bash_history run ls .bash_history then cat .bash_history from the home directory

<img width="313" height="543" alt="image" src="https://github.com/user-attachments/assets/de05bf66-6ba0-40ea-a339-199ca36ef7c6" />

## Deliverable 7: 3 new Linux commands
* **grep:** searches for a given word, phrase, or pattern in a file with the syntax “grep [options] PATTERNS [file]” and will print each line that matches the pattern in the file, which, if not specified, will be the current working directory. There are many options for grep that will alter or change the output; for example, -c will suppress the normal output and instead print a count of matching lines for each input file
* **cp:** Stands for copy, and will copy SOURCE to DESTINATION or multiple sources to a DIRECTORY. The cp command follows the syntax “cp [option] source destination.” An example of an option for the cp command would be -b, which will make a backup of each existing destination file
* **mv:** Stands for move, and will either rename SOURCE to DESTINATION or move SOURCES to a DIRECTORY. The mv command follows the syntax “mv [option] source destination” or “mv [option] source source source destination” with the destination needing to be a directory. An example of an option for the mv command is -n, which will prevent it from overwriting an existing file. 
 
