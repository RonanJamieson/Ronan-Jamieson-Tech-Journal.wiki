# Step 1 - Install and Configure PuTTY:
* On your AD01 VM, disable IE Enhanced Security Configuration by going to the Local Server tab in the left sidebar of Server Manager and finding it in the properties section, likely on the right
* In whatever web browser you choose, download and install PuTTY, selecting the 64-bit x86 install
* Configure via PuTTY with the host name dhcp01-yourname and connection type SSH, then log in with the account you created on dhcp01

# Step 2- Install, Configure, and start DHCP Services
## Install:
* run "pwd && hostname && whoami" to confirm everything worked correctly
* Run "sudo dnf install -y dhcp-server"
## Configure:
* Use sudo -i to gain root priviledges
* Run "cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak"
* Run "sudo vi /etc/dhcp/dhcpd.conf"
* Type "i" to enter insert mode
* Add the following under the comments:

<img width="427" height="214" alt="image" src="https://github.com/user-attachments/assets/c905dec1-468c-489b-9a4c-b9ab13e1ef4a" />

* Press "esc" to re-enter command mode and then type ":wq"
* Run "cat /etc/dhcp/dhcpd.conf" to make sure it saved correctly

## Start:
* As root, type "systemctl start dhcpd"
* Then type "systemctl status dhcpd" to see if it is working
* Additionally, type "systemctl enable dhcpd" to enable the service to start on boot

## More Configuration:
* Type "firewall-cmd --list-all" to see the default firewall, which allows the services dhcpv6-client and SSH, which we will add DHCP to
* Type "firewall-cmd --add-service=dhcp --permanent" to add the DHCP service permanently
* Type "firewall-cmd --reload" to reload the firewall configurations
* Type "firewall-cmd --list-all" to check if DHCP was added; it should look like this

<img width="539" height="556" alt="image" src="https://github.com/user-attachments/assets/63e4488e-0fa2-4cd0-a20f-a1984f84b33f" />

* type exit, then exit again to exit PuTTY

# Step 3 - Windows 10 DHCP Client
* Log into wks01 VM using privileged account (adm account from Lab 02)
* Press the Windows key and Open "ncpa.cpl" --> Ethernet --> Properties --> Internet Protocol Version 4 (TCP/IPv4)
* Configure the networking to use dynamic addressing rather than static addressing by changing the bubble to obtain addresses automatically
* Before changes:

<img width="386" height="443" alt="image" src="https://github.com/user-attachments/assets/6e8d50cc-e125-49b0-9cab-17f92ec099cd" />

* After changes:

<img width="387" height="442" alt="image" src="https://github.com/user-attachments/assets/507f340b-ee18-4176-827d-f88de9096d20" />

# Step 4 - Deliverable 5:
## BOOTP: 
* Used before DHCP was developed, clients are identified by their MAC address and assigned a specific IP address.
* BOOTP does not use dynamic address assignment, meaning each client must be identified in the BOOTP configuration (slow, annoying)
* Because DHCP is based on BOOTP, it can support BOOTP clients by specifying the address of the bootstrap server and boot file name options and then turning on BOOTP support for the entire system. 
* Despite support being available, it is still better to use DHCP because BOOTP maps a single IP to each client, meaning the IP is not reusable by another client. 
* [[Source | https://www.ibm.com/docs/en/i/7.5.0?topic=concepts-bootp]]

## DHCP Failover:
* Allows two Microsoft DHCP servers, a primary and failover partner, to replicate IP address leases and settings to ensure high availability 
* All scope information, including active leases, is shared, enabling either DHCP server to assume responsibility if one becomes unavailable
* The sharing of the scope information also allows both DHCP servers to provide leases at the same time to provide load balancing
* Figure illustrating how components and settings are shared between two DHCP servers with fail-over enabled:

<img width="353" height="319" alt="image" src="https://github.com/user-attachments/assets/c4206b5d-bbce-4a01-885e-c25be3e28f35" />

* The scope, once again including active leases, and configurations are shared using an object called the "DHCP failover relationship" 
* Failover relationships are only ever between two DHCP servers; however, you can have multiple failover relationships, each can be with different DHCP servers.
* DHCP failover only supports DHCPv4, not DHCPv6
* The two DHCP servers in the relationship will attempt to maintain a persistent TCP/IP connection
* There are 2 modes for DHCP Failover: Hot standby mode, load balance mode
* In hot standby mode, one DHCP server provides the main services, with the other server just waiting on standby if the main one becomes unavailable; in this case, it is important to have reserved IP addresses for the standby server to use, which is configured as a percentage of the total scope (default 5%)
* In load balance mode, which is the default mode, the two servers simultaneously serve IP addresses, with the two servers handling DHCP client requests based on a percentage load balance that's default is 50%. If one DHCP server loses contact with its failover partner, it will begin granting leases to all DHCP clients. 
* [[Source | https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-failover]]

## DHCP Relay:
* A DHCP relay is an agent running on a router or Layer 3 switch that forwards DHCP messages between clients on one subnet and a DHCP server on another. * DHCP Discovery uses broadcasts, which are not passed between subnets by routers, so the relay agent intercepts these broadcasts and unicasts them to the configured server, which allows clients to obtain IP addresses from a centralized DHCP server they cannot directly reach. 
* Unicast is a one-to-one transmission from one point in the network to another; in this case, the router that received the DHCP Discovery broadcast and sends it to the DHCP server.
* When a client makes a DHCPDISCOVER broadcast, the relay agent on the client's local gateway will receive it and fill the gateway IP address field so the DHCP server knows which subnet the request came from
* The DHCP server will send its reply packets to the relay, which it then delivers to the client
* DHCP Relays enable centralization by allowing a few servers or even a single server to serve multiple subnets instead of a server on every segment.
* [[Source | https://trainingcamp.com/glossary/dhcp-relay/]]



