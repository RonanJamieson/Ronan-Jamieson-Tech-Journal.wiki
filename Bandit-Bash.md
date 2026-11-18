# Lab Prep:
* In AD02's command line, enter timedate.cpl to make sure it matches the current time and the Eastern time zone

<img width="654" height="520" alt="image" src="https://github.com/user-attachments/assets/45a61f18-52a6-4251-813d-8ab15b1cfbc8" />

* Next, create a notepad file named datetime.cmd (make note of the path for calling it) and copy the following syntax to get the displayed output

<img width="718" height="278" alt="image" src="https://github.com/user-attachments/assets/fdf969ce-c1fa-464f-9bea-e6fc2a1c8ceb" />

# Level 0:
* To start Bandit Dash, in a command prompt, run "ssh bandit0@bandit.labs.overthewire.org -p 2220". The password is bandit0
* "ls" to read what is in that directory; the file readme will appear
* Then "cat" readme to get the password to move on to level 2 (password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR)
* To move to level 2, exit bandit0 and do the same ssh but with bandit1 instead: "ssh bandit1@bandit.labs.overthewire.org -p 2220"

# Level 1:
* Run "cat ./-" to get around the problems with a dashed file name, the ./ represents the explicit path prefix and gets around issues with dashed filenames (password: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB)
* Move to level 3 the same way as level 1 -> 2

# Level 2:
* "ls" to see the file name
* It has spaces, which typically indicate separate files, so put the file in quotations when "cat" -ing it 
* run "cat ./"--spaces in this filename--" (password: 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME)
* You know what to do

# Level 3:
* Run "cd inhere" to go to the correct directory
* Run "ls -a" the "-a" includes hidden files in the listing of the directory. 
* Run "cat ...Hiding-From-You" (while this file has leading "."s, typically to read a hidden file, add a single "." in front = "cat .filename")
* Password is: xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq

# Level 4:
* run "cd inhere" to go to the correct directory
* next run "cat ./* .* to read all files in the directory, including hidden ones and ones with "-"s
* The only human-readable output is the password: 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG

# Level 5: 
* run "cd inhere" to go to the correct directory
* now run "find . -type f -size 1033c ! -executable" --> points to ./maybehere07/.file2
* The "." represents the current directory for "find" to search
* the "-type f" indicates we are looking for a file
* the "-size 1033c" indicates we are looking for a file of 1033 Bytes in size
* The "! -executable" indicates we are looking for a file that IS NOT executable
* "cat ./maybehere07/.file2" password: pXa26xhMWaC2SvDotA4r9EgZkulOeSBW

# Level 6: 
* Run " find / -group bandit6 -user bandit7 -size 33c"
* the "/" after find tells the computer to search the entire system
* the "-group bandit6" specifies the file group owner to be bandit6 similar to the "-user bandit7" which specifies the file is owned by the user bandit7
* Permission was denied for every file besides "/var/lib/dpkg/info/bandit7.password"
* "cat /var/lib/dpkg/info/bandit7.password" password: Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3

# Level 7:
* run: grep -C 1 -- "millionth" data.txt
* the -C 1 tells the computer to pull the files directly adjacent to "millionth"
* the -- separates the operative commands of -C 1 from the target, which is the word "millionth" in the file data.txt 
* password: VR1ljMayciFxbnUokuQmJFw6QC9VKtub

# Level 8:
* run: sort data.txt | uniq -u
* "sort" will sort data.txt alphabetically, and then it is piped with | into:
* "uniq -u" only outputs lines that are completely unique; it must be sorted first because uniq only checks adjacent lines
* password: EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl

# Level 9: 
* grep -a -- "=====" data.txt
* The -a forces grep to read the file as a text file; since this file is binary, this is necessary
* password: B0s2khmbT9u0geKuOoVGW3JZKhndE3BG

# Level 10: 
* This password is in a base64-encoded file, so we will run: base64 -d data.txt
* The -d specifies decoding the file
* password: pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro

# Level 11:
* run: cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
* cat reads the file and pipes it into tr 'A-Za-z' 'N-ZA-Mn-za-m' to undo the original rotation
* tr (translate) followed by 'A-Za-z' 'N-ZA-Mn-za-m' tells the computer to take the uppercase and lowercase alphabet and rotate it 13 positions
* password: GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

# Level 12: 
* First, create a temporary directory to work in: "mkdir /tmp/grub" then "cd /tmp/grub"
* Then copy data.txt to it: "cp ~/data.txt ." and rename it "mv data.txt data"
* Convert data into its binary equivalent to apply decompression: "xxd -r data > binary"
* Use "file" to determine the compression on binary: "file binary"
* It is gzip, so the file must be renamed: "mv binary binary.gz" (change file extension to operate)
* Then decompress with: "gunzip binary.gz"
* Run file again: "file binary"
* The compression is bunzip now: "bunzip2 binary"; this will output into binary. out
* File again: "file binary.out"
* The compression is gzip again: "mv binary.out binary.gz" then "gunzip binary.gz"
* File again: "file binary"
* The compression is Tar now: "tar -xf binary" then "ls" to see data5.bin
* Use rm to remove unneeded files: "rm binary data"
* File again: "file data5.bin"
* The compression is still tar: "tar -xf data5.bin" then "ls" to see data6.bin
* Remove data5.bin: "rm data5.bin"
* File again: "file data6.bin"
* The compression is bzip2: "bunzip2 data6.bin"
* File again: "file data6.bin.out"
* The compression is Tar again: "tar -xf data6.bin.out" then "ls" to see data8.bin
* File again: "file data8.bin"
* The compression is gzip again: "mv data8.bin data8.gz" then "ls" to see "data8"
* File again: "file data8"
* The file is not compressed (ASCII text): "cat data8"
* password qQYQiHOBPR8zR61qxYqX45quvihF2uzk

# Level 13: 
* This level does not have a password stored for this user, so we use a private SSH key to get into bandit14; the key is stored in the hint file "sshkey.private" 
* So we have to SSH using a key, which requires the -i flag
* ssh -i sshkey.private -p 2220 bandit14@localhost
* Unfortunately, this doesn't work because OverTheWire doesn't let us SSH into a new session while SSH'd into it, so we have to copy the private key to our local device using the scp command 
* exit the SSH
* create a directory to copy into: "mkdir overthewire" then "cd overthewire" (write path: C:\Users\Administrator\overthewire)
* now use scp: scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private ." (-P must be capital; the colon separates the address from the file location; the dot just copies it to the current directory)
* Now SSH using the private key: "ssh -p 2220 -i sshkey.private  bandit14@bandit.labs.overthewire.org"
* As bandit14, go to the correct directory: "cd /etc/bandit_pass"
* Then read its password: "cat bandit14"
* password: aaWecNkG4FhxJQxz07uiwzVP6bJiYS65

# Level 14:
* This password is stored on localhost: 30000; we can use netcat to connect to this service using the password from bandit14
* Run: "cat /etc/bandit_pass/bandit14"
* Run: "netcat localhost 30000" and type in the password
* password: pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

# Level 15:
* It is explained that we must connect using SSL; this can be accomplished using openssl and s_client. Additionally, this level's password is required
* Run: "openssl s_client -connect localhost:30001"
* password: kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

# Level 16:
* For this level, the password is stored on a localhost port in the range 31000 to 32000 so we have to use ncat to find the one with the running service
* Run: "nmap -sV -T4 -p 31000-32000 localhost" (the -sV identifies the version of the service; the -T4 speeds up the scan)
* We will get a few ports with running services, but port 31790 is the correct one based on the information regarding its unrecognized service
* Run: openssl s_client -connect localhost:31790 -quiet (I added the -quiet because it wasn't working, and this fixed it; something with read R BLOCK)
* Type in level 16's password; it will output an SSH key that needs to be highlighted, then right-click on it
* Create a temporary directory and a file in it: "mkdir /tmp/random_sshkey" "cd /tmp/random_sshkey" "touch private.key" "nano private.key"
* Now in the nano editor for private.key, right-click; it should paste the key highlighted earlier. Ctrl+X and save
* Change the file permissions with "chmod 400 private.key"
* Now we have to copy this private key onto our local machine like in level 13:
* Go to the local folder for Bandit Bash: "cd overthewire"
* "scp -P 2220 bandit16@bandit.labs.overthewire.org:/tmp/random_sshkey/private.key ."
* Now SSH using this private key: ssh -i -p 2220 private.key bandit17@bandit.labs.overthewire.org
* Get the password: cat /etc/bandit_pass/bandit17
* password: pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2

# Level 17:
* For level 17, there are two files, passwords.new and passwords.old, the password for this level is the only change between the files
* Use: diff passwords.old passwords.new (diff looks for the difference between the two files)
* Password: OQxXZjELndr90zuhOTDYBEomI0SZITXI

# Level 18:
* This level will instantly disconnect the user because logins using the default shell "Bash" have been disabled
* So instead of trying to log in and create a connection, we can just run a command as bandit18 with ssh, since we know the password is in a file "readme"
* Run: ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
* password: KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI

# Level 19:
* Run: "ls" to see the file bandit20-do
* Run: "ls -l" to see its permissions; it's owned by bandit20
* The hints for this level indicate we need to execute it so: "./bandit20-do"
* It tells us that it lets us run a command as another user, specifically bandit20
* We want bandit20's password, which will be stored like all other passwords, so: "./bandit20-do cat /etc/bandit_pass/bandit20"
* Password: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA

# Level 20: 
* Run "ls -l" to see the executable "suconnect" which connects to a user-specified port and reads a line of text at that port. If the line of text is the current password, then it provides the next password
* So we need to put the current password on a port, which can be done with netcat
* Run: "echo 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA | netcap -l -p 1234 &" (the -l flag indicates to set up a listener and the -p flag specifies the port to set it up on, lastly the & tells the computer to run it in the background)
* Run: ./suconnect KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI
* Password: bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY






