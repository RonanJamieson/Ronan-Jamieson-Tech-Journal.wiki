# Static Routing:
* A **Static Route** is a list of IP addresses to which data traffic can be forwarded and has been manually entered into either a router's or a computer's routing table. 
* The most common static route used in a host computer is the **Default Gateway**, which specifies where the data traffic is to be sent when the destination address for said data is not within the same LAN or is otherwise unknown. When a route is not specified for a subnet in your network, the default one is always used. 
* To obtain the routing tables for a host PC computer, one must enter the command "netstat -r" in either the command prompt or the Mac OS terminal.
* To configure a static route between two routers, one must enter the "ip route" command into the router's configure terminal prompt (config)#".
* The "ip route" command has the following syntax: Router(config)#ip route <destination><subnet mask><next hop>