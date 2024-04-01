### What was this lab's objective?
In this lab, I used my knowledge of Cisco's simulation tool, packet tracer, and applied it to real hardware devices by configuring a CISCO router using Putty. This involved switching between modes, changing and saving configuration settings, and configuring a specific interface. 

### Troubleshooting:
* We had several issues with our router, including routers booting in the wrong mode, Putty not recognizing keyboard input, and accidentally booting up a switch. Eventually, we acquired a working router and found our issue to lie in our USB/Serial Console cable, which we switched out to eventually get the lab to work. Some other minor issues involved trying to execute commands in the wrong mode, and to solve this in the future I included a comprehensive explanation of each mode at the bottom of this page.

### Screenshot #1 - commands available in EXEC Mode
![image](https://github.com/rune-Seregina/net-150/assets/143445394/2d8156c1-9205-4893-8ecd-c1d615a3633f)

### Screenshot #2 of section of config
![image](https://github.com/rune-Seregina/net-150/assets/143445394/0874b72c-b13f-4b3c-93f1-c604189d3636)

### Screenshot #3- section of config showing new hostname
![image](https://github.com/rune-Seregina/net-150/assets/143445394/54dc6132-ecf9-4ab2-a4fa-fd9e3d9c7656)

### Screenshot #4: Output from the show interface command that displays the interface hardware (MAC) address (in xxxx.xxxx.xxxx hex format) and the IP address/mask you set (192.168.3.133)
![image](https://github.com/rune-Seregina/net-150/assets/143445394/82b9488e-e713-4873-9cca-b76a78a0c451)

### Screenshot # 5:  Show that you removed the hostname configuration using "no"
![image](https://github.com/rune-Seregina/net-150/assets/143445394/c7dac93c-22e6-4f03-8edc-674292d2b276)

### Screenshot #6 showing that the Fast Ethernet 0/0 kept it's IP address that you set
![image](https://github.com/rune-Seregina/net-150/assets/143445394/c329bc5e-1f3a-4ab8-adc2-1e6b81b9fbd2)

#### How to use Putty to connect to a Cisco device
* Find COM # for USB Serial Port in Device Manager > Open putty.exe > Connection type Serial + COM # 
#### How to enter Privileged mode on a Cisco device
* "enable", prompt should change to Router#
#### How to get "help" and prompts for commands  on a cisco device
* "?" to see all available commands in current modes
* "?" also shows what to input next in a command
* command hierarchy prompts:
* * Router> User Exec - basic monitoring commands

<br></br>
* * Router# privileged exec - all commands
* * Router(config)# Global configuration commands
* * * Router(config-if)# interface level commands within global config
* * * Router(config-router)# engine level commands within global config
* * * Router(config-line)# line level commands within global config

#### How to auto-complete commands on a Cisco device
* tab autocompletes commands once you start typing! (eg. "inter + tab" makes interface)
#### How to go into Configure Mode
* "configure terminal" or "config t"
* "exit" to go back to privileged 
#### How to view the configuration
* "show running-config" or "show run"

#### How to remove config items
* "no [configuration to be removed]" eg. "no hostname"
#### How to save the config
* copy running-config startup-config" or "copy run start"
#### How to restart/reload a cisco device
* privileged mode > "reload"
* "do" runs commands in privileged mode
 