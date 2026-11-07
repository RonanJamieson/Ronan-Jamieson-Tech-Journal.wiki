# Looping:
* Run the following commands: 
* $mypath = $env:Path
* Write-Host $mypath
* foreach($item in $mypath.split(';'))
* {
* Write-Host $item
* }
* Then press Enter twice to get the following output:

<img width="1291" height="279" alt="image" src="https://github.com/user-attachments/assets/7e0713b9-10b1-4b16-b9ba-bdf820c69432" />

# Aliasing and Get-ChildItem:
* The commands "dir" and "ls" really point to the PowerShell cmdlet (performs an action and typically returns an object to the next command in the pipeline) Get-ChildItem, as seen with the commands below:

<img width="1291" height="769" alt="image" src="https://github.com/user-attachments/assets/a048f7a4-e3c0-4a4e-80b6-9b770446d27f" />

## To create your own alias, run: Set-Alias -Name [alias you're assigning] -value [command to assign to said alias]:
* Two examples of this are featured below; the first is creating the alias "ifconfig" for "ipconfig" and the other creates the alias "his" for "history"

<img width="855" height="342" alt="image" src="https://github.com/user-attachments/assets/c7bf1275-bb26-4400-9257-7a5d27a1bf61" />

<img width="757" height="329" alt="image" src="https://github.com/user-attachments/assets/4aa95751-f3ab-42fd-b459-7228cba1a152" />

# Creating a script:
* To allow scripting in PowerShell, run it as administrator (you will have to use an AD controller account) and run the command: 
Set-ExecutionPolicy RemoteSigned -Scope LocalMachine

<img width="972" height="263" alt="image" src="https://github.com/user-attachments/assets/2fbd04bc-2d12-427b-9a2f-9d8614f75262" />

* Run the following commands (ignore the error; I did it twice)

<img width="915" height="448" alt="image" src="https://github.com/user-attachments/assets/f714a884-cb0d-46d3-a740-6bdd94f2ebe7" />

* Now, in the scripting directory, run "notepad servers.ps1" and copy the commands above into it, then save. If you "cat" the file, it should output this:

<img width="425" height="120" alt="image" src="https://github.com/user-attachments/assets/21e97067-863c-43eb-8988-360a8e5363d5" />

* Navigate through the file explorer to find the scripting folder and open servers.ps1 to edit it. Make the following change:

<img width="296" height="224" alt="image" src="https://github.com/user-attachments/assets/3ad52d5b-e656-4063-a772-1bcf464ed82b" />

* When executed, it should do this:

<img width="520" height="488" alt="image" src="https://github.com/user-attachments/assets/b19958a5-ab4d-4276-829b-b3db31d34a33" />

# Parameters:
* In the scripting directory, still, run: notepad .\params.ps1 and copy the code below

<img width="369" height="180" alt="image" src="https://github.com/user-attachments/assets/c98d1b20-386c-4c7b-823f-b27b1387b12d" />

* Then in powershell run .\params.ps1 -listofthings .\servers.txt

<img width="616" height="85" alt="image" src="https://github.com/user-attachments/assets/1ef508ca-6c75-4286-82ee-aa00ce88a53a" />

* Now run notepad .\resolve.ps1 and write the following to get the output shown:

<img width="884" height="368" alt="image" src="https://github.com/user-attachments/assets/f34300ed-a107-4515-ad59-d170e9c5f8be" />

# Remote PowerShell:
* On AD02, open PowerShell and run the following commands to list the computers, and then start an SSH-like session on FS01

<img width="735" height="411" alt="image" src="https://github.com/user-attachments/assets/2a68ae67-2145-4986-93fd-6562bd1d204f" />

* You can also execute commands without being in a session; type exit to leave the session, then run the following command where "hostname" could be any command you like

<img width="766" height="68" alt="image" src="https://github.com/user-attachments/assets/64dd5583-33ab-4792-ba73-bf475b083178" />

# Deliverable #6:
* I used the following command to create a group in my Active Directory that actually uses the correct file path, as shown below:

<img width="884" height="365" alt="image" src="https://github.com/user-attachments/assets/c73a971e-a3ab-4f9a-b536-ceefb9c12d60" />

* I used the following commands to create a new AD member and add them to the new group 

<img width="623" height="239" alt="image" src="https://github.com/user-attachments/assets/ab0b7795-28a5-4068-8ede-922e56ebccd6" />

# Deliverable #7:
* The first thing I did was make sure the network profile was set from public to private, as that can prevent PS-Remote from working. I did so by running the command "Get-NetConnectionProfiles" in PowerShell; however, I found the network category was actually "DomainAuthenticated" which, after some research, is not a problem, so I moved on to other problems.
* So next I tried enabling PS Remoting with the command "Enable-PSRemoting -Force"
* This seemed to work:

<img width="625" height="172" alt="image" src="https://github.com/user-attachments/assets/08f99119-8ed1-4bda-9398-57a19a91a796" />





