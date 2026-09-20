# To secure ssh from remote root access on rocky I:
* Logged into dhcp01-ronan as ronan through PuTTY on my ad01 VM
* Ran "sudo nano /etc/ssh/sshd_config"
* Pressed Ctrl + W to search and typed in "PermitRootLogin"
* Changed the value to "prohibit-password"
* Pressed Ctrl + X, then Y, and Enter to save
* Logged out of ronan and tried logging in as root, which did not work

# The difference between /var/log/btmp and journalctl -u sshd:
## /var/log/btmp is a BINARY log file that records bad or failed login attempts:
* It stores failed attempts such as incorrect passwords or invalid IDs
* It stores the username, IP address, and timestamp of the failed entry

## journalctl accesses the systemd journaling system 
* The -u filters by a specific systemd unit
* The sshd following -u is the specific systemd unit we are looking for
* journalctl requires elevated privileges, hence the use of sudo
* So altogether, sudo systemd -u sshd searches the systemd journaling system for entries relating to the sshd service

## The big differences:
* The first method opens a log file for all failed login attempts, whereas the other one searches for sshd logs
* Both show us our failed logins, but they get the logs from different places
