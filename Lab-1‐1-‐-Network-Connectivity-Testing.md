### What was this lab's objective?
In the pre-lab, I installed a Windows 10 machine as well as creating a new Kali machine using an ISO image file onto my VMware workstation. Then, I used cmd to collect information about my machine including my IPv4 address, subnet mask, and default gateway, and used commands such as ping, tracert, and nslookup to test and observe connectivity.

### Fill in the following information for your Ethernet Adapter  (1 Point): Add screen capture 
IPv4 Address: 192.168.3.28 <br></br>
Subnet Mask: 255.255.255.0 <br></br>
Default Gateway: 192.168.3.250 <br></br>
![image](https://github.com/rune-seregina/net-150/assets/143445394/b2caf858-092d-4d57-b352-cbc324ef6f4b) <br></br>

### Run the command ipconfig /all. Fill in the following information: (1 Point) Add screen capture. <br></br>
Physical Address(of your active port): 00-0C-29-59-6B-EF<br></br>
DNS Servers: 192.168.4.4, 192.168.4.5, 192.168.4.3 <br></br>
![image](https://github.com/rune-seregina/net-150/assets/143445394/0789f0d6-63ce-4855-9716-e7cae7b0ba8b)<br></br>

### To test connectivity, we often use the ping Ping the IPv4 address of your default gateway i.e. ping 192.168.0.1 where 192.168.0.1 is the address you wrote down in 8-3. Take Screenshot of Successful Ping of Default Gateway (0.5 point)
![image](https://github.com/rune-seregina/net-150/assets/143445394/a4fa4867-7ea5-4136-8df2-9dc175367050) <br></br>

### Now test connectivity to an outside source. Run the command ping www.google.com. Take Screenshot of Successful Ping of [www.google.comLinks to an external site.](http://www.google.com/)  (0.5 point) 
![image](https://github.com/rune-seregina/net-150/assets/143445394/a3501bd6-4734-42c2-9985-ccd1fea27a58) <br></br>

### Ping the IP address of the person to your right or left. How are the results different from pinging Google?
![image](https://github.com/rune-seregina/net-150/assets/143445394/87c557a4-a170-4058-858a-f800205c0091) <br></br>
Pinging my classmate was faster than pinging google- with a round trip taking an average of 0ms for my classmate and a round trip taking an average of 10ms for google. The TTL for pinging google was 55 while the TTL for pinging my classmate was 128. <br></br>

### How many hops were there between you and google? What are the names of the routers? (1 Point) Add screen capture.
![image](https://github.com/rune-seregina/net-150/assets/143445394/b5912d8d-57bf-4891-850f-3e0f0f0be32b) <br></br>
The names of some routers are features in the screen capture while some routers only list their IP address. <br></br>

### Answer the following:  Add screen capture. Type bing.com How many IP addresses are assigned to bing.com?
![image](https://github.com/rune-seregina/net-150/assets/143445394/be2d25c1-319f-4a39-a0ec-f6fa87aea8de) <br></br>
3 IP addresses are assigned to bing.com

### Type www.champlain.edu. How many IP addresses are assigned to champlain.edu?Take a screenshot of the cmd window and submit  (0.5 point))
![image](https://github.com/rune-seregina/net-150/assets/143445394/cf5881b7-3c1f-42f2-bd94-f46ff53cfd98) <br></br>
1 IP address is assigned to champlain.edu <br></br>

### Useful commands:
ipconfig /all- a command to display various information about IP address, adaptors, subnet mask, default gateway, DHCP server, and DNS servers <br></br>
ping- a command to test whether a specific host is reachable over an IP network <br></br>
tracert- a command to display a list of hops that data travels through from the machine to a destination IP <br></br>
nslookup- a command that displays information/records about a specified DNS server 
