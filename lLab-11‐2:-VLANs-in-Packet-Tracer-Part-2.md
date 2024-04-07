### What was this lab's objective?
Using the research in 11.1 and the lab instructions, I simulated a "router on a stick" scenario with 3 VLANs using router sub interfaces. I successfully connected the VLANs so they would be able to ping each other using the router.

### Packet Tracer:
#### VLAN 10 error fix:
* config t
* interface FastEthernet0/0.10
* no encapsulation dot1Q 10 native
* encapsulation dot1Q 10
* ip address 192.168.10.1 255.255.255.0
### Post screenshot of GigabitEthernet0/1 configuration
![image](https://github.com/rune-seregina/net-150/assets/143445394/c58cde4c-7a76-43f6-ab14-465012c6901c)<br></br>
I used GigabitEthernet0/2 since 0/1 was already in use.

### Post screenshot of Router-3rd Floor Switch connection
![image](https://github.com/rune-seregina/net-150/assets/143445394/0f907dda-e689-4565-b209-9ec2d4e476f4)

### Post screenshot of Router VLAN database
![image](https://github.com/rune-seregina/net-150/assets/143445394/d1cc6532-bea1-41a2-92dd-35cc84bd3bbb)

### Post screenshot of above commands run in Router
![image](https://github.com/rune-seregina/net-150/assets/143445394/9bd608b7-59f1-4157-a1cd-f7845baf10c3)

### Submit: Screenshot of ENG-PC1 pinging ACT-PC3
![image](https://github.com/rune-seregina/net-150/assets/143445394/4656229a-9940-45a8-af39-d4f45fcff0c7)


