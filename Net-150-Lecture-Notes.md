# 1/25/2024 Defining LAN and Network Topologies
* network types are not strictly defined: eg. champlain as a LAN has MAN characteristics by connecting to lakeside campus
* NFC - near-field connectivity, used to define things like apple pay, credit card tap, door access tap

#### LAN
* ethernet- protocol & standards for wired comm 
* wifi- protocol & standards for wireless comm (usually at the end of comms, device to access point. 
* * wireless can be extended (5g hotspot > cell tower))
* star topology: central device (switch) that all devices connect to
* * modern enterprise network: star-mesh hybrid <br></br>
![images](https://github.com/rune-Seregina/net-150/assets/143445394/d67fb45a-9244-4fbc-acb2-4902132a751f) <br></br>

# 1/29/2024 Intro to the OSI Model
![OSI-Model-Layers](https://github.com/rune-Seregina/net-150/assets/143445394/fe66aed0-c7fc-4428-b5b5-139b74ce736f) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/e39cd9a8-39fa-469b-98fb-05e1c14d9a34) <br></br>

* network- what are the source and destination IPs
* transport- what application is this? what protocol?
* data link- local network- what particular device does it go to?

### Why does it matter?
* help narrow down problems
* computer programming
* tech vendors selling new products
* frame discussions/terminology/provides common language
* trying to use one protocol to traverse different types of media?? nope
> * modular: change certain elements for efficiency 

## MAC Address
* every device that connects to the internet is given a unique 48-bit identifier on its network interface
* OUI- organization unique identifier
* physical address but no network location - used in conjunction with IP addresses (which exist on the OS)

# 2/1/2024
* LAN - layer 2 communication (MAC address to MAC address/NIC to NIC)
> * as opposed to the 2nd definition of a network of a literal local area
* hubs (layer 1) - less sophisticated than switches, just sends packets to all ports 
* switches (layer 2) - can parse packets for source/destination MAC addresses and build a CAM/MAC/Lookup table
> * called flooding when it acts as a hub (doesnt know source MAC address, goes to all ports)
* threats on the LAN: attacker and victim need to be on same network (MAC spoofing/flooding, ARP spoofing/etC)
## ARP
* PC1 wants to know PC3s MAC but only knows IP
> * send out broadcast: who has [IP]
> * PC3 will reply with source and destination MAC

# 2/8/2024 - ARP and LAN Review, routing
* Router- 2 interfaces; ISP --> internet
* each hop, header changes system to system for source and destination logical addresses

* no routing? every packet must go to every system
* broadcasts domains will not cross a router
* routing table: network, mask, next hop, interface
* * direct connect: automatically added to table
* * static: manually typed into router config (does not scale well)
* * dynamic: use protocols so that routers can send routing information to their neighbors
* router needs to know: how to get to the ISP
* default route/gateway of last resort... destination network not in table? send it to ISP

# 2/19/2024 - Routing overview
* router : each port has a MAC address and can be assigned an IP address
* ex: router has an interface/address in both Network1 and Network2 and can pass traffic between them
* even if two routers have a connecting network: each router is only aware of networks it is directly connected to

# 2/26/2024 - Subnetting
* CIDR notation -
* 10.24.36.8/8 > subnet mask? > 255.0.0.0 (11111111.00000000.00000000.00000000)
* 10.24.36.2/12 > subnet mask? > 255.240.0.0
* 10.25.36.2/23 > subnet mask? > 255.255.254.0 // how many hosts on network? 9 bits > 2^9 = 512 - 2 = 510
* 10.24.36.2 | 255.255.244.0 > prefix mask? > /19
* 10.24.36.2 | 255.255.255.192 > prefix mask? > /26
* Champlain college: 216.93.144.0/20
![image](https://github.com/rune-Seregina/net-150/assets/143445394/0d9b2114-695d-471d-a623-b441a3236402) <br></br>
* All 0s in a host ID = the network itself (cannot be assigned to a host)
* All 1s in a host ID (.255) = broadcast (cannot be assigned to a host)
* Reserved ranges: 127.0.0.0/8 = loopback, 169.254.0.0/16 = link-local host only, 224.0.0.0/4 = multicast
***
* subnetting example:
* University assigned 153.104.0.0/16 
* West campus: 500 users ... subnet /23 
* Central campus: 1000 users ... subnet /22
* East campus: 500 users ... subnet /23
* Wireless: 1600 users ... subnet /21 > 153.104.8.0 (1101 1000 0000 1/000 0000 0000 = 11 host bits, 2046 usable IPs from 153.104.8.1 to 153.104.15.254)
* based on this table: 
#### Subnetting Table
![image](https://github.com/rune-Seregina/net-150/assets/143445394/ab7a745e-4403-469f-a62b-4253ca8be3e8) <br></br>

# 3/18/2024 Routers
![image](https://github.com/rune-Seregina/net-150/assets/143445394/f74f225c-12fa-4d0e-a5b2-e3cdbca73939) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/24a62a54-a127-42f4-99be-cdc442b4fa5c) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/dcf5b4aa-e047-4339-9e7f-12607a75755f) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/8576af89-4926-4bf3-bbf2-893f601021ea) <br></br>


* Router tables need:
* * network address
* * subnet mask
* * next hop
* * interface
![image](https://github.com/rune-Seregina/net-150/assets/143445394/ea6a2944-aee3-4025-92de-b5c773f8264d)

# 03/21/2024 Cisco IOS
* basically one big config file; two versions
* * startup-config (latest version that was saved)
* * runnig-config (current version running in memory, all changes made since last save)

* command modes
* * user EXEC mode: basic monitoring and status commands
* * * router>
* * privileged EXEC mode: admin access (like root)
* * * router#
* * * enable or en
* * global config mode: device-wide config settings
* * * router(config)#
* * * configure terminal or config t 
* * interface config mode" configure interface setings
* * * router(config-if)#
* * * interface ethernet 0

* "do" will run a command even if you aren't at the right privilege level
* ex. "do show run"
* remove smth > "no"

# 03/25/2024 Dynamic Routes
* automatic creation of routing tables
* RIP: router information protocol
* * IGP: the process running on routers within an organizations network
* * * interior gateway protocol (RIPv2, OSPF, ISIS)
* * EGP: the process running between routers bordering directly connected ISP networks (between organizations)
* * * exterior gateway protocol (BGP)
* * * why? scaling, hierarchy, administrative boundary, policy

* Dynamic IGP:
* distance vector (ex. RIPv2)
* routers send out broadcasts/multicasts with their routing table (every 30-60 seconds)
* other routers listen + update their tables accordingly
* preference is based on hops

* Alternative to distance vectors: link state IGP
* open shortest path first (OSPF is most common)

* On Packet Tracer:
* global config command: router rip (enables rip)
* command: version 2 (enables RIPv2)
* use 1 or more network commands to identify connected networks: network 192.168.0.0 etc

# 04/01/2024 Intro to VLANs
* all computers in a building connect to 1+ switches
* Scenerio: 3 story office building with 3 teams that are spread out across all floors but need their own networks
* * 3 switches for each floor? a mess
* * 1 switch per floor with each switch configured to be split into 3 subnets
* A VLAN: a group of devices on one or more LANs that are configured to communicate as if they were on 1 switch but based on logical instead of physical connections
* * they define broadcast domains in a layer 2 networks
* trunk port: a physical connection of 2 switches
* * can carry multiple VLANs and allows VLANs to span across multiple switches

# 04/11/2024 - Wireless Networking
* typical computer networking uses twisted pair and fiber optic cables to interconnect LANs (bits move via electrical pulses through cables)
* benefits of wireless: increased mobility, easier to expand, simpler install, cost effective
* drawbacks: slower transmission, less secure
* IEEE 802.11 - wireless LAN standard that defines physical &  medium access control layers (how data moves through the air, addressing and collision avoidance)
* wireless management protocols
* authentication
* association
* data delivery
* privacy
* access points: units that interconnects data from the wireless LAN to the wired network
* SSID: wifi name, like VLANs for wireless LANS (one access point, multiple networks)
* Wfi channels operate primarily at 2.4 GHz frequency
* wifi security: authentication and encryption
* WPA2 authentication: PSK (password for SSID) or enterprise (ex champ w username + password)

# 04/15/2024 DHCP
* dynamic host configuration protocol
* assigns and tracks IP addresses on a network
* DORA: discover, offer, request, acknowledgement
* factors: how frequently do clients join and leave?

# 4/22/2024 Troubleshooting
* Steps to diagnosis: gather info, analyze info, eliminate possible causes, formulate hypothesis, test hypothesis, solve problem
* 6 approaches: top-down approach, bottom-up approach, divide-and-conquer approach, follow-the-path approach, spot-the-differences approach, move-the-problem approach
* top-down: finding the highest OSI layer that is still working
* bottom-up: go from the lowest layer up
* divide-and-conquer: for more complex systems, its helpful to isolate where the problem is and then used another approach

# 04/25/2024 Network Defense and Intrusion Prevention
* attack steps: recon, identify vulnerabilities, exploit
* OSINT (open-source intelligence) can be used for recon
* * domain registrations
* network defenses
* * access control, firewalls, IDS, IPS
* router rules can be created (access control lists) that drop certain types of traffic (spoofed addresses, certain protocols)
* network address translation: use private IP addresses internally that translate to public IPs over the internet
* * have security benefits: no inbound connections
* firewalls control traffic in and out of a network
* * layer 3 rules: IP address rules: which IP addresses are allowed to communicate with certain other IP addresses?
* * layer 4 rules: allows specific protocols/ports to be allowed or not allowed
* * layer 7 firewall (new gen): can inspect entire packets, set rules on layers 3&4 PLUS info in data such as URLs, applications (regardless of ports)
* IDS: monitors network traffic for suspicious patterns and alerts sys admins
* IPS: same as IPS: can drop/block suspicious traffic
* * signature-based IPS: looks for known bad activity and blocks traffic
* * reputation-based IPS: maintains and blocks traffic from a list of "bad" IPs and domain names that is frequently updated
* * anomaly-based IPs: inspects traffic flows, picks up abnormal activity, blocks misbehaving hosts
* VPNs: encrypted remote access to prevent packet sniffing
* secure wireless: authenticated and encrypted wireless network to prevent eavesdropping