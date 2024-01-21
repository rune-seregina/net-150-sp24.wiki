# Chapter 1
### vocab
* IANA (internet assigned numbers authority)- the agency that assigns IP addresses to computer networks
* NIC (network interface card)- the electronic hardware used to interface a computer to a network
* ports- physical I/O interfaces of networking hardware
* intranet- internal network for file and resource sharing

### levels of networks
* local area network  
_network of users that share computer resources in a limited area_ <br></br>
_defined by topology (shape of connected devices) and protocol (set of rules for exchanging information_
* enterprise network
_network used by a large company_ <br></br>
* campus area network
_collection of two or more interconnected LANs in a limited geographic area_ <br></br>
* metropolitan area network
_network of computers in a metropolitan area_ <br></br>
* metro ethernet
_an extension of ethernet beyond internal network infrastructure_ <br></br>
* personal area network
_connects electronic devices within a user's immediate area_ <br></br>
_eg. a user's bluetooth headphones and smartphone_ <br></br>
* wide area network
_uses the telecommunication network to interconnect sites that are geographically distributed throughout a region, the country, or the world_ <br></br>

## the OSI model
_a seven-layer model that describes network functions_
* 7 - application layer - supports applications - HTTP
* 6 - presentation layer - protocol conversion/data translation - ASCII
* 5 - session layer - manages sessions - SQL
* 4 - transport layer - ensures packet transfer - TCP
* 3 - network layer - provides routing decisions - IP
* 2 - data link layer - provides for the flow of data - MAC addresses
* 1 - physical layer - signals and media - fiber cables

## ethernet
_defined as a "carrier sense multiple access with collision detection protocol for LAN"
* computer "listens" for data traffic and is able to avoid collisions if two devices try to broadcast data simultaneously
* uses a frame format: sends data in "frames" containing headers, the data, and a trailer <br></br> 
![image](https://github.com/rune-seregina/net-150/assets/143445394/b96ce4e7-5566-4d04-aa1a-6d53699ba7de) <br></br>
* * preamble: binary sequence used for synchronization 
* * start frame delimitator: 8bit binary sequence that indicates the start of the frame
* * source/destination MAC address: unique media access control address
* * length/type: indication of number of bytes in the data field
* * data: variable length of data being transferred
* * pad: brings the number of bytes up to the minimum amount, 64, if necessary
* * frame check sequence: value used for error detection

### ip addresses
* network number: portion of ip address that defines an ip packet's source or destination network
* host number/address: portion of ip address that defines location of a networking device on the network
* IP internetwork: network that uses IP addressing for identifying networked devices

### wired vs wireless networking 
#### wired:
* * faster network data transfer speeds, lower costs // labor-intensive and expensive
#### wireless
* * user mobility, simple installation, no cables // security issues, slower network data transfer speeds

### home network components
* hub: used to interconnect networking devices, but received data goes through all ports
* switch: also used for interconnecting networking devices, establishes direct connection from sender to destination without passing traffic to other networking devices
* network adaptor: see NIC
* router: connects LAN to internet (or two other networks)
* SSID (service set identifier): number that identifies a wireless network
