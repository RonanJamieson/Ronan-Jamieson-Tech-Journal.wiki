# DNS Video:
* **DNS** stands for Domain Name System, and it takes an actual name (**domain name**) and translates it into an **IP address**
* Every time a user searches for a **domain** in a web browser, a dot is added to the end of the **domain** address, called **the Root**, which represents the root of the internet's namespace
* Before utilizing **DNS**, both the OS and search engine will check if they already know the **IP address** of the given **domain**, which will either be configured manually on the computer or will be stored in cache 
* Assuming neither the OS or seach engine knows the IP address for the domain, the OS is configured to ask the **Resolving Name Server** to look for the address. The **resolving name server** is configured manually or automatically within an **OS**. 
* All **Resolving Name Servers** or **DNS resolvers** are pre-configured to know the **Root name servers**, which are the top level of the DNS hierarchy. The **Root** added to the end of a web search is there to signify the start of the DNS process and tells the **Resolving name server** to start at the **Root name server**, which will direct it to the next level, that being the **Top-level domain servers**
* There are 13 **Root name servers** going from a-m, following x.root-servers.net, which are typically all preconfigured in a "root hints file"
* **Top-level domain servers**, or **TLD servers** for short, tell **resolving name servers** where to find the **authoritative name server**, which is the next level in the DNS hierarchy
* **Authoritative name servers** store the official records for a domain, providing the final answer, that being the **IP address**, to lookup requests by **resolving name servers**
* Whenever a **domain** is purchased, the **registrar** is told which **authoritative name servers** the **domain** will use; in turn, the **registrar** then tells the organization responsible for the **TLD servers**, that being the **registry**, telling them to update the **TLD name servers**. 

## Step-by-step example of a DNS request:
* Step 1: The user types "www.example.com" into a web browser, and the root is added to the end, making it "www.example.com."
* Step 2: The OS and browser check if they know the **IP address** for www.example.com. This will either be configured on the computer or in the cache. Assuming they do not know the **IP address**, the operating system will ask its configured **resolving name server** for the **IP address** of "www.example.com."
* Step 3: The **resolving name server** will check if it has the IP address for "www.example.com." in its cache. Assuming it does not, it will query the pre-configured **Root name server** 
* Step 4: The *Root name server** does not know the **IP address** of "www.example.com." but it does know the address for the ".com" **TLD server**, which it provides to the **resolving name server** that caches this address and then goes and queries it for "www.example.com."
* Step 5: The **TLD server** does not know the **IP Address** for "www.example.com." but it does know the *authoritative name servers** address for "example.com." which the **resolving name server** will store in cache before querying the **authoritative name server** for "www.example.com."
* Step 6: The **Authoritative name server** for "example.com." knows the **IP address** of "www.example.com." and gives it to the **resolving name server**, which caches it before returning to the OS, providing it with the **IP address**, allowing the user to access the desired site. 

# Diagram of DNS hierarchy:

<img width="1600" height="570" alt="image" src="https://github.com/user-attachments/assets/b8f2accd-9dc8-42cf-b23f-983314d20f34" />

Source: https://blog.bytebytego.com/p/a-crash-course-in-dns-domain-name

# Ports used by common services, including DNS:
* **DNS** uses port 53 for both **UDP** and **TCP**, with **UDP** handling packets under 512 bytes and **TCP** handling packets over 512 bytes
* **TCP:** Transmission Control Protocol, port 53
* **UDP:** User Datagram Protocol, port 53
* **LDAP:** Lightweight Directory Access Protocol, port 389
* **NTP:** Network Time Protocol, port 123
* **SMB:** Server Message Block, port 445
* **SSH:** Secure Shell, port 22
* **TELNET:** A client-server application protocol providing access to virtual terminals of remote systems on a LAN or the internet, port 23
* **HTTPS:** Hypertext Transfer Protocol Secure, port 443
* **KERBEROS:** A secure computer network authentication protocol, port 88
* **DHCPv4_CLIENT:** **DHCP** stands for Dynamic Host Configuration Protocol, port 80 



 
