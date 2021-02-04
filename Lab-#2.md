# Lab 2.1

The lab focused on using Packet Tracer to build a networking system connecting switches with workstations. The lab additionally asked the student to use a command prompt to test the connection between PC(0) and PC(1) by sending an echo request through the cables and switch.

**How do you deploy workstations and switches in Packet Tracer?**

You can deploy both workstations and switches by clicking on network devices located on the bottom left of the application. There were different sections for workstations, switches, routers, and more. You simply click and drag the network device onto the template. 

**How do connect these devices with cables?**

You can deploy cables by clicking on the lightning bolt located on the bottom left of the application. You simply connect the wire onto the corresponding port of the workstation and then connect the other end of the wire to the switch/other network devices. 

**How do you access the command-line terminal on a Packet Tracer PC?**

To access the command prompt, you first left click on the workstation that you want to use. There is a bar on the top that has different sections. You click on the command prompt application. 

# Lab 2.2

## Part #1:

**Default Gateway IP Address**

184.171.152.250

**ping ip_address_of_gateway**

/ping 184.171.152.250

The /ping command allows me to test the connection between my workstation and the network IP address to see if the connection is live and/or to see if I can get a response. 

## Part #2:

In this lab, the user used WireShark and the filter "ICMP" to collect the Source and Destination MAC addresses. The user additionally was asked to find the MAC address of their personal workstation and the (Router) Default Gateway. 

**ICMP Ping Request: What are the source and destination MAC addresses**

Source MAC Address: 54:05:DB:31:AB:76

Destination MAC Address: 00:00:5E:00:01:6C

**ICMP Ping Response: What are the source and destination MAC addresses**

Source MAC Address: 00:00:5E:00:01:6C 

Destination MAC Address: 54:05:DB:31:AB:76

**What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?**

Workstation's NIC: 54:05:DB:31:AB:76
Default Gateway Router interface (NIC): 00:00:5E:00:01:6C

## Part #3:

**ICMP Ping Request: What are the source and destination MAC addresses**

Source MAC Address: 54:05:DB:31:AB:76
Destination MAC Address: 00:00:5E:00:01:6C 

**What appears to be the MAC address of the Instructor's PC?**

The instructor's MAC address appears to be: 00:00:5E:00:01:6C 

## Additional Journal Questions

**How did you find the Ethernet interface to use for Wireshark?**

When I did the command "ipconfig/all" I looked for the "Ethernet Adapter Ethernet" network driver. I saw that I had an active IPV4 address which meant this was the port receiving/sending the TCP/IP packets. 

**Did you use any filters to find your ping packets?**

Yes, I used the "icmp" filter on WireShark to filter through my network activity to find ping requests. 


**Where did you find the MAC addresses within the network packets?**

Within the 2nd layer on WireShark "Ethernet II" I was able to find the destination and source addresses through the first two drop-down columns.

**Include any other commands you used, issues you encountered, and troubleshooting steps you took.**

"ipconfig/all" - Shows networking information for both physical and networking drivers. 
"ping" - Shows traffic between your workstation and other network devices. 





