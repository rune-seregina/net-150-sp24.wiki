### What was this lab's objective?
In this lab, I set up a basic LAN using Cisco's packet tracer and gained familiarity with the basic tools and procedures within the program such as assigning IP addresses, viewing MAC addresses, connecting devices, viewing the switch table, and using ARP and ICMP. 

#### **Packet Tracer basics:** <br></br>
**Deleting components:** On the upper toolbar on the left side, choose the X symbol, delete component, and switch back to cursor <br></br>
**Assigning IP addresses:** select device > Config > FastEthernet0 > enter IP <br></br>
**Access switch CLI:** switch > CLI > type "enable" for admin mode > (if "config", type exit for basic admin mode) <br></br>

![image](https://github.com/rune-seregina/net-150/assets/143445394/0f9a0d46-77a8-467f-ac8c-d1c626738aca)
### What is the MAC address of the ethernet adapter on PC0?
001.C7C5.0B34
### Is there an IP address?
No, it is not connected so it has not been set yet.
### Hold the mouse over the switch to see the configuration. Are there IP addresses assigned?
There are no IP addresses assigned yet. 
### Click on PC0 - Desktop Tab, Open the Command Prompt, Type arp  –a to  see the arp table and review to see if there are any entries
![image](https://github.com/rune-seregina/net-150/assets/143445394/277f653a-2c97-474a-a0c0-6213a39e3797) <br></br>
After assigned IP addresses, still no entries
### Review the table format for Mac Address and Port
![image](https://github.com/rune-seregina/net-150/assets/143445394/c4c8ffce-333d-4a03-b5d3-94706c61572f)
### Screenshot showing successful ping between PC0 and PC3:
![image](https://github.com/rune-seregina/net-150/assets/143445394/8709fd02-d9c4-4a90-b019-dff7424c2a6e)
### Complete the a table like the following 
![image](https://github.com/rune-seregina/net-150/assets/143445394/5d6eb592-69fb-4f57-8f0e-01c60c4f5f2e) <br></br>
MAC Address . . . Port<br></br>
001 . c7c5.0b34 , Fa0/10<br></br>
000c.cfec.7418 , Fa0/13<br></br>
0060.70d7.b631 , Fa0/11<br></br>
00e0.8fd3.085d , Fa0/12<br></br>
### Screenshot of Packet Tracer showing all 4 PC's connected to switch 
![image](https://github.com/rune-seregina/net-150/assets/143445394/d54b912f-276d-4d59-a0cc-e4de92997ea4)


