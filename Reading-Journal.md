# Chapter 1
### key terms
* IANA (internet assigned numbers authority)- the agency that assigns IP addresses to computer networks
* NIC (network interface card)- the electronic hardware used to interface a computer to a network

### levels of networks
* local area network  
_network of users that share computer resources in a limited area_ <br></br>
_defined by topology (shape of connected devices) and protocol (set of rules for exchanging information_
* enterprise network
* campus area network
* metropolitan area network
* metro ethernet
* personal area network
* wide area network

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

## ip addresses
* 