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

## journalctl 
https://www.google.com/search?q=journalctl+-u+sshd&sca_esv=846755d55f34d0dc&rlz=1C1RXQR_enUS1184US1185&biw=1920&bih=911&sxsrf=APpeQnsGq5Bks4gJudkI6dfsrbk81S9AhA%3A1789843097299&ei=mdauaqbuEeufptQPpu7p4AE&ved=2ahUKEwjmnpKQpfuWAxXrj4kEHSZ3GhwQ4dUDegQIBhAM&uact=5&oq=journalctl+-u+sshd&gs_lp=Egxnd3Mtd2l6LXNlcnAiEmpvdXJuYWxjdGwgLXUgc3NoZEjJU1AAWK85cAJ4AZABAJgBaqABrQuqAQQxOC4yuAEDyAEA-AEBmAIQoAKjCcICCxAAGIAEGIoFGJECwgIREC4YgwEYsQMYgAQYigUYjQbCAgUQABiABMICCxAuGIAEGLEDGIMBwgILEAAYgAQYsQMYgwHCAg4QLhiABBiKBRixAxiDAcICERAuGIAEGIoFGI0GGLEDGIMBwgIKEC4YgAQYigUYQ8ICDhAuGMcBGLEDGNEDGIAEwgILEC4YgAQYsQMYtAfCAggQABiABBixA8ICCBAuGIAEGLQHwgIIEAAYgAQYtAfCAgsQLhiABBjHARivAcICERAAGIAEGIoFGJECGLEDGIMBwgIGEAAYFhgemAMAkgcEMTQuMqAHiIkBsgcEMTIuMrgHnQnCBwYwLjEwLjbIByyACAE&sclient=gws-wiz-serp