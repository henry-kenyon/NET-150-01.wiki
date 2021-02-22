# Summary of the lab

The basis of this lab is to get a general understanding of how computers can communicate over a multilayer switch regardless of not being connected to the same default gateway.

# Questions for the lab

* What is the Source and Destination MAC address of the packet as it arrives at the switch? 

Source MAC Address: 000B:BE90:7E62

Destination MAC Address: 00E0:A3EB:0E01


* What is the Source and Destination MAC address of the packet as it leaves the switch?

Source MAC Address: 00E0:A3EB:0E01

Destination MAC Address: 0060:3E0D:65A0

* Why does the Destination MAC of the packet arriving at the switch NOT match the Source MAC of the packet leaving the switch? 

The ping request is coming from PC0 as that system is going through the switch in order to communicate with PC1. The reason that source and destination MAC Addresses do not match is because the request from the switch is not going to PC0 yet but, it is going to PC1.

# Journal related questions

* How do you set the gateway address on a workstation in Packet Tracer?

Right click on the PC, config, fastethernet0, and then enter the IP address into the default gateway box. 

* How do you set the IP and subnet mask on different interfaces of a multilayer switch?

right click, config, and then select the interface you're trying to write CAM data in for, and then enter the data. 

* How do you enter simulation mode in Packet Tracer?

There is a button on the bottom right hand side that says 'Simulation', the user would go ahead and click that and then click the play button. 

* How do you set which types of packets you want to see in Simulation Mode?

edit filters, and then select the packets you're trying to view. 