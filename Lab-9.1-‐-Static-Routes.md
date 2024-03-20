### What was this lab's objective?
I practiced setting up connected networks using routers and static routing protocols in Packet Tracer. This involved setting up 4 networks as well as 2 router networks which let me gain understanding of router ports and how they can be connected. Then, after configuring all the IPs and default gateways, I used the routers' command lines to set up the necessary static routes for traffic to be able to cross between all the networks.
### Notes:
* static routes: manually entered lists of IP addresses for forwarding data traffic
* routing tables can be obtained using **netstat -r**
* options > preferences > always show port labels in logical workspace
* Use text and ellipses to label networks and router ports for clarity
* Use CLI to make static routes ("exit" any existing directories, or "enable" "configure terminal"), use "ip route (destination) (subnet mask) (next hop)" (destination is the network ip , next hop is the router network ip)

### 1. Label all networks with NET ID
### 2. Label router ports with IP addresses.
### 4. All PCS need correct IP addresses.
![image](https://github.com/rune-Seregina/net-150/assets/143445394/d45140ea-8807-4312-abfc-a71750e1f122)
### 3. Add static routes to all routers.
* Router 1: <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/313dcfe5-7f53-46d4-b7fb-c7245eac0cd9)
* Router 2:<br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/a44bd19d-634b-4988-856b-143792b5d7ec)
* Router 3: <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/f171b430-d355-415c-97c4-97adaf6d6ba4)
### 5. Test Machine need to be able to ping all PCS in each network.
![image](https://github.com/rune-Seregina/net-150/assets/143445394/c25263d9-b640-4ac1-a7bb-45a0607014b6) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/72a32715-2c75-434e-a08c-13ed9d748f71) <br></br>
![image](https://github.com/rune-Seregina/net-150/assets/143445394/4f639ac2-eb34-458d-966f-7e118af257c6)
### 6. Complete the below IP Table.
![image](https://github.com/rune-Seregina/net-150/assets/143445394/0ceb7344-6c67-439a-8d5b-21ac4b5c6ec6)

