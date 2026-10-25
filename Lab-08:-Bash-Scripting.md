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

# 

