# Creating new users, groups, and directories:
* To create alice, bob, and charlie, I used "useradd" followed by each name. I then assigned passwords using "passwd" followed by each name (separate lines of code) 
* To create the groups marketing and management, I used groupadd followed by the name of each group, respectively. (separate lines of code) 
* To assign the new users to these new groups, I used "usermod -aG" followed by the group, then the name of the user
* To create the new directories, I used mkdir followed by /directory name

# Assigning group permissions
* To allow members of the marketing group to write in the directory, I first changed the group assigned to the marketing directory to the marketing group using "chgrp marketing /marketing". Then I edited the file permissions of the directory to allow users within the marketing group to write as well using the command "chmod g+w /marketing". I did the same for management

# Creating /marketing/newproducts.txt and making it so Bob can write, and the marketing group can read
* use "su - bob" while in root to temporarily become bob
* create the file newproducts.txt so that bob is the owner (echo "new products" > /marketing/newproducts.txt)
* Change the file's group to marketing so that charlie can also read it (but not write) using "chgrp marketing /marketing/newproducts.txt"
* run exit to return to root for next steps
* As root, change the permissions of the marketing directory so that others cannot read, write, or execute within it with "chmod o-rwx /marketing/"
* Make sure the permissions are drwxrw____ by running "chmod u+rwx /marketing" and "chmod g+rw /marketing"

# Creating /management/bobreview.txt and making it so that it so that Alice can write, and the management group can read, and no one else can
* use "su - alice" while in root 
* create the file /management/bobreview.txt (echo "bob review" > /management/bobreview.txt)
* Change the file's group to management to make the file readable to all managers "chgrp management /management/bobreview.txt"
* exit
* As root, change the permissions of the management directory so that others cannot read, write, or execute within it with "chmod o-rwx /management/"
* Make sure the permissions are drwxrw____ by running "cmod u+rwx /management" and "cmod g+rw /management"
* Check with ls -ls /management

# Diagram for rwx permissions [[source | https://unix-intro-bajicv.readthedocs.io/en/latest/chmod/]]:

<img width="1024" height="340" alt="image" src="https://github.com/user-attachments/assets/15506778-f05e-44a0-8843-cd40d9854be2" />




