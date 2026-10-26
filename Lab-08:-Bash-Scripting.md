# Setup:
* on wks02 download PuTTY and open web01-ronan using SSH through 
* sign in to Web01 as a named Linux user (ronan)
* Elevate to root privileges with "sudo -i"
* (Ignore) To determine your bash version among other crucial system details, run "Write-Host ; Write-Host "Who is logged in atm? ; whoami ; Write-Host ; echo "Which OS is this on atm?" ; hostname ; Write-Host"
* run: echo ; echo "What is the version of BASH atm?" ; bash -version | grep version ; echo ; echo "Where is BASH's file path?" ; which bash ; echo
* Keep the results in mind:

<img width="740" height="246" alt="image" src="https://github.com/user-attachments/assets/4e808f0c-f63d-4b63-8e49-c2a63bb52d95" />

* The [[PATH environment variable | https://linuxconfig.org/linux-path-environment-variable]] is very important as it tells your Bash interpreter which directories to scan for applications that match you command, to determine the path run "echo $PATH" Also keep these results in mind

<img width="620" height="55" alt="image" src="https://github.com/user-attachments/assets/9c0110ef-ad20-474c-88af-4da93b91672e" />

* To show all [[environment variables | https://www.techrepublic.com/article/linux-101-what-are-environment-variables/ ]], run "evn" after
* go back to the named user with exit and then check the PATH again with "$PATH" it will be different than when you're root
* You can make it so that all users have the same path by editing a file in /etc [[(more information | https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html]])
* You can change the path for specific users by modifying the .bash_profile and .bashrc files, which are user-specific 
* Go back to normal user with exit and check the path with echo $PATH

<img width="751" height="99" alt="image" src="https://github.com/user-attachments/assets/599b0f88-c074-41d2-b707-4e1be0515180" />

# Start Scripting:
* run "nano info.sh" to create and edit a script called info
* Replicate the following for info.sh:

<img width="486" height="207" alt="image" src="https://github.com/user-attachments/assets/aa24a8a0-ecc0-4a0f-86e9-e884947bcaf8" />

* ctrl x, then Y to save; next, run the script by running "bash info.sh"
* while you can pass the script as a file parameter with "bash info.sh" it is more common to change its file permission to an executable which makes it prepended with ./ To do so run "chmod +x FILENAME" in this case "chmod +x info.sh"

<img width="636" height="328" alt="image" src="https://github.com/user-attachments/assets/7a0f85bb-db13-4e92-ab03-f78e2cde47da" />

* Now run info.sh as an executable by running "./info.sh"

* create the script groups with "nano groups.sh" and copy below

<img width="636" height="328" alt="image" src="https://github.com/user-attachments/assets/f34b3cac-d25c-45e6-8525-d66229c3a3ed" />

* Then "chmod +x groups.sh"
* Create a new script passwords with "nano passwords.sh" then copy and chmod +x passwords.sh" after

<img width="934" height="218" alt="image" src="https://github.com/user-attachments/assets/4b972569-a6bf-49da-b4ed-1a94098f0ba7" />

# Brace expansion:
* Install the tree package using "sudo yum install tree -y"
* Run "mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2" followed by "tree bashstuff/"
* should look as follows: 

<img width="614" height="254" alt="image" src="https://github.com/user-attachments/assets/a3fc4fad-f46c-4f26-becc-cc2290bf0b77" />

* create a loop script with "nano loop.sh" and copy the following:

<img width="656" height="170" alt="image" src="https://github.com/user-attachments/assets/d1bb551d-c345-49a5-aa8f-11094d6e4b01" />

* Copy the loop script to a new file called "pingSweeper.sh" with "cp loop.sh pingSweeper.sh"
* Edit pingSweeper with nano
* Copy what is below to meet deliverable 3:

<img width="210" height="171" alt="image" src="https://github.com/user-attachments/assets/9b8f19c4-3829-45cb-9def-1f5de6053e09" />

* nano nslu.sh - make nslookup script

<img width="374" height="183" alt="image" src="https://github.com/user-attachments/assets/91fcf8a2-95c9-4a06-9f47-d41880f48114" />

* Make pingSweeper script ask for input
* $1 and $2 act as parameters that the script must be ran with and they set the bounds of the range for pinging

<img width="553" height="213" alt="image" src="https://github.com/user-attachments/assets/d0cfc2b6-1390-4c74-b6cc-990ac652d502" />
