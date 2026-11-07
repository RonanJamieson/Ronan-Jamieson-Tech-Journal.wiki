#Looping:
* run the following commands: 
* $mypath = $env:Path
* Write-Host $mypath
* foreach($item in $mypath.split(';'))
* {
* Write-Host $item
* }
* Then press enter twice to get the following output:

<img width="1291" height="279" alt="image" src="https://github.com/user-attachments/assets/7e0713b9-10b1-4b16-b9ba-bdf820c69432" />

# Aliasing and Get-ChildItem
* The commands "dir" and "ls" really point to the PowerShell cmdlet (performs an action and typically returns an object to the next command in the pipeline) Get-ChildItem as seen with the commands below:

<img width="1291" height="769" alt="image" src="https://github.com/user-attachments/assets/a048f7a4-e3c0-4a4e-80b6-9b770446d27f" />

## To create you own alias run: Set-Alias -Name [alias you're assigning] -value [command to assign to said alias]:
* Two examples of this are featured below, the first is creating the alias "ifconfig" for "ipconfig" and the other creates the alias "clr" for "clear"

<img width="855" height="342" alt="image" src="https://github.com/user-attachments/assets/c7bf1275-bb26-4400-9257-7a5d27a1bf61" />



