### What was this lab's objective?
In this lab, I experimented with default gateways and setting IP addresses on different interfaces of a multilayer switch to understand (some of) the importance and application of routing. 

#### How do you set the gateway address on a workstation in Packet Tracer? <br></br>
Select device > Config > Settings > enter address within "Gateway"
#### How do you set the IP and subnet mask on different interfaces of a multilayer switch? <br></br>
Select switch > Config > FastEthernet0/x > input address under IP Configuration
#### How do you enter simulation mode in Packet Tracer? <br></br>
Click "Simulation" (bottom right corner) > Show all/none > Edit filters > Choose protocol 
#### How do you set which types of packets you want to see in Simulation Mode? <br></br>
See above

### SUBMIT screenshots of a successful ping between PC0 and PC1 (2 points) and a successful ping between PC0 and PC2 (2 points)
![image](https://github.com/rune-seregina/net-150/assets/143445394/83cb9cc4-6421-403f-b478-c6432aa9d070)
### What is the Source and Destination MAC address of the packet as it arrives at the switch? (1 point) SCREEN CAPTURE
Source MAC address: 000B.BE907E62 >> Destination MAC address: 00E0.A3EB.0E01 <br></br>
![image](https://github.com/rune-seregina/net-150/assets/143445394/1d8b9dc1-3d14-40db-8bc9-c9dd68c84c57)
### What is the Source and Destination MAC address of the packet as it leaves the switch? (1 point) SCREEN CAPTURE
Source MAC address: 00E0.A3EB.0E01 >> Destination MAC address: 0060.3E0D.65A0<br></br>
![image](https://github.com/rune-seregina/net-150/assets/143445394/a6a71cc2-536a-411e-831d-26b081a8d6fd)
### Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch? (3 point)
The destination MAC address is the address of the switch, the recipient of the packet, while the source MAC address of the packet leaving the switch is the same device (so, same MAC address), the sender of the packet.


