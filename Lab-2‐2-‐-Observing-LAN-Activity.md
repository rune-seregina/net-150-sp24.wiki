### What was this lab's objective?
The objective of this lab was to explore the difference and relationship between MAC addresses and IP addresses as well as learn observe the terminology and the function of the OSI model as it is implemented using a packet capturing tool (Wireshark). By pinging a device in the LAN and a device outside of the LAN I observed and drew conclusions about the function of MAC addresses.
<br></br>
* NIC- Network Interface Card
* See Lecture Notes 1/29/2024 for more info
<br></br>

One question that arose during my lab was the MAC address of the device within the LAN and the device outside of the LAN having the same MAC address. While this will be discussed next lecture, I assume this is an observation meant to lead to the conclusion that MAC addresses are only used within the LAN so the default gateway is the MAC address used to reach the final destination of the IP address.

### Capture a "ping" to the default gateway
> Type "ipconfig /all" (Windows) or "ip route show" (Linux) and record the IP address of the default gateway <br></br>
> ![image](https://github.com/rune-seregina/net-150/assets/143445394/19b4a8ee-14ed-4f03-a7f7-0407081e9061) <br></br>
### Inspect the results in Wireshark: Default Gateway Inspection
#### Ping request: What are the source and destination MAC addresses (Not IP Addresses) SCREEN CAPTURE
![image](https://github.com/rune-seregina/net-150/assets/143445394/04919736-cd46-4a1b-82cd-74dbf4506621) <br></br>

#### Ping reply: What are the source and destination MAC addresses SCREEN CAPTURE
![image](https://github.com/rune-seregina/net-150/assets/143445394/6ebef3d2-9e63-44d0-959e-31c0b3a125fd) <br></br>

#### Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?
* The MAC address of my workstation's NIC is 00:0c:29:92:68:59
* The MAC address of my Default Gateway Router interface is d0:81:c5:23:bd:80

### Repeat the Wireshark capture of a ping - but this time use www.timeslive.co.za.
#### What is the first IPv4 IP address from the site? SCREEN CAPTURE
![image](https://github.com/rune-seregina/net-150/assets/143445394/c34944c5-ec0f-45e9-b878-e526b9ba8626) <br></br>
The IP address for this site is 142.250.65.179
### Inspect the results in Wireshark
#### Record: What are the source and destination MAC addresses SCREEN CAPTURE
![image](https://github.com/rune-seregina/net-150/assets/143445394/26671e61-0fc5-4337-8d1b-eb609e450065)



