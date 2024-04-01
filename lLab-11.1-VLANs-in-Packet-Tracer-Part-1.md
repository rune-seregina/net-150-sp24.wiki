### What was this lab's objective?
In this lab, I learned how to configure and connect VLANs in packet tracer by simulating 3 networks on different floors that had to be connected using 3 switches.
### Packet Tracer Notes
* Configuring VLANS: Switch > Config > VLAN Database > number (e.g. 10) + name (e.g. ENG) "Add"
* * IOS equivalent: configure terminal > vlan 10 > name ENG
* Interface > FA0/1 > VLAN 10 or for trunk G0/1 > Trunk > all VLANs selected
* * IOS equivalent: interface FastEthernet0/1 > switchport access vlan 10
* Connect PCs to switches with regular cables and connect trunk ports with crossover cables

### Screenshot of ENG-PC1 pinging ENG-PC2 (2 Points)
![image](https://github.com/rune-Seregina/net-150/assets/143445394/b2711f25-03c9-4f6f-9ba7-dce807e24aa5)
### Screenshot of MKT-PC2 pinging MKT-PC3 (2 Points)
![image](https://github.com/rune-Seregina/net-150/assets/143445394/491b3d42-2b4d-4135-ac5d-2c8f61e6eace)
### Screenshot of ACT-PC1 pinging ACT-PC3 (2 Points)
![image](https://github.com/rune-Seregina/net-150/assets/143445394/34158666-3bd0-4575-8cf8-970f53d284e5)
### Answer to question: Why can't PC's on different VLANs ping one another? (3 Points)
Even though they are physically connected to the same switch, the PCs are virtually separated into distinct networks and broadcast domains and therefore cannot communicate to each other through a switch. 

### RESEARCH ROUTER ON A STICK AND KNOW HOW TO IMPLEMENT IT!
Router on a stick is a VLAN network topology in which a router connects uses a single cable to communicate between multiple VLANs on a switch. By creating virtual sub-interfaces on a router, routing tables for multiple VLANs can be configured on a single interface. Helpful link: https://networklessons.com/cisco/ccna-routing-switching-icnd1-100-105/how-to-configure-router-on-a-stick