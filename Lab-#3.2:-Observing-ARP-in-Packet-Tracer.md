# Lab #3.2: Observing ARP in Packet Tracer

This lab is having the user go over the fundamentals of ARP and how the requests/responses function within a network. The lab also goes over basic networking fundamentals and how to assign system specific networking information. 

**Question #1: What is the MAC address of PC0?**

000C.CF92.1399

**Is there an IP address?**

No, there is not an IP address.

**Hold the mouse over the switch to see the configuration. Are there IP addresses assigned?**

No, there are no IP addresses assigned on the switch.

**MAC Address and Port list**

   
| MAC Address | Port |
| ------------| ----------|
| 0002.1767.31cd | Fa0/2 |
| 000c.cf92.1399 | Fa0/1 |
| 00d0.ff91.46ee | Fa0/4 |
| 00e0.f760.c784 | Fa0/3 |

**How do you assign IP addresses and subnet masks to PCs in Packet Tracer?**

The user would right-click on the pc, click on the port/NIC you're going to be using (in my case, I used the ethernet one), and then you just enter the corresponding information into the boxes asking for the IP address and Subnet Masks. 

**How do you enter admin mode on the CLI in Packet Tracer?**

The user would enter "enable" into the command line and that would put the user into "root" mode. This allows the user to make administrative commands. 

**How can you view the MAC address table from the CLI in Packet Tracer?**

The user would enter into the command line on the CLI `show mac-address-table`, this command allows the user to see the MAC addresses and the ports that the computers/MAC addresses are assigned to. 