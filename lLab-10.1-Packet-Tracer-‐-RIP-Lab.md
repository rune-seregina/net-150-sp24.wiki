### What was this labs objective?
Building on top of knowledge of static routes, I learned one of the protocols for dynamic routing and how to set it up in Cisco's packet tracer, namely RIPv2. 
### RIPv2 on Packet Tracer:
* global config command: router rip (enables rip)
* command: version 2 (enables RIPv2)
* use 1 or more network commands to identify connected networks: network 192.168.0.0 etc
* exit > exit > "show ip route" to show routing table

<br></br>

* See: Troubleshooting RIP in Lab 7.1
* For general troubleshooting, use simulation mode to view packets to see where things go wrong
### Show IP Route:
#### Router 2:
![image](https://github.com/rune-Seregina/net-150/assets/143445394/d16d52ce-7eed-470f-a8b5-79b050d5343e) 
#### Router 1:
![image](https://github.com/rune-Seregina/net-150/assets/143445394/6599b9c1-4030-42ba-8b3d-69d9e97e2270) 
#### Router 3:
![image](https://github.com/rune-Seregina/net-150/assets/143445394/58575307-2b07-46f4-81d1-dcd0131bb751) 
### Inbound PDU Details
#### Router 1 > Router 2
![image](https://github.com/rune-Seregina/net-150/assets/143445394/6f63cb7f-24da-4cd1-a4d2-bbef2402fdd5) 
#### Description:
Router 1 gives information to Router 2 about 3 networks in its database: 10.10.10.0 (where the subnet mask is 255.255.255.0 and the next hop is 10.10.20.1), 192.168.10.0 (where the subnet mask is 255.255.255.0 and the next hop is 10.10.20.1), and 192.168.20.0 (255.255.255.0 and the next hop is 10.10.20.1). Router 2 either adds this information to its routing table or updates it if applicable.
#### Router 3 > Router 1
![image](https://github.com/rune-Seregina/net-150/assets/143445394/da08e1af-18c2-4f0b-b8f2-65d8f6db4fdf) 
#### Description:
Router 3 gives information to Router 1 about 1 network in its database: 192.168.10.0 (where the subnet mask is 255.255.255.0 and the next hop is 10.10.10.2). Router 1 either adds this information to its routing table or updates it if applicable.