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
* the -- seperates the operative commands of -C 1 from the target which is the word "millionth" in the file data.txt 
* password: VR1ljMayciFxbnUokuQmJFw6QC9VKtub

# Level 8:
* run: sort data.txt | uniq -u
* "sort" will sort data.txt alphabetically, and then it is piped with | into:
* "uniq -u" only outputs lines that are completely unique; it must be sorted first because uniq only checks adjacent lines
* password: EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl

# Level 9: 
* grep -a -- "=====" data.txt
* the -a forces grep to read the file as a text file, since this file is binary this is necessary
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

