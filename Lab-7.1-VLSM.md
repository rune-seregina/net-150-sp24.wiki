### What was this lab's objective?
Using background information, I was tasked with creating appropriate subnets and configuring the connected sub-networks in Cisco's network simulation tool, packet tracer. This involved assigning appropriate IP addresses to each device (and router interfaces) on each section of the network and testing their connectivity. 

### Packet Tracer Tips & Troubleshooting 
_in this lab, I had an error where I mistyped a subnet as 255.255.255.248 instead of 255.255.248.0. If general troubleshooting doesn't help, it would be helpful to go through and look for possible small inconsistencies._ <br></br>
#### Setting up RIP
*  Config > RIP
* CLI > type "version 2"
* Config > add network (e.g. 172.16.0.0)
#### Troubleshooting (resetting) RIP
* Remove 172.16.0.0 from RIP 
* Run the command "version 2"
* Add network (e.g. 172.16.0.0) back to RIP 
* Save the config to NVRAM
* Reboot the router

# Deliverable 1:
![image](https://github.com/rune-seregina/net-150/assets/143445394/eb33d24a-254b-43f5-b426-940869f0679d)

# Deliverable 2:
![image](https://github.com/rune-seregina/net-150/assets/143445394/64aee224-e48c-47ba-a114-b1d84f3314d8) <br></br>
Note, I changed "Engineering Last to Sales Last" PDU to Sales Last to Engineering Last since the last device on the engineering network was not equipped with a CLI. 

# Deliverable 3
The packet tracer portion of the lab was very useful to apply my learned subnetting knowledge into a simulated example. In the future, I want to remember to pay very close attention to detail when manually typing in IP addresses and subnets as it is very difficult to go back through each one to find the mistake(s). 
