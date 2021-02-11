# Lab 3.1: ARP Observation

This lab was focused on observing Address Resolution Protocol operations and drawing conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.

**How to open an Admin Command Prompt**

The user would the windows logo located towards the left bottom hand corner of their keyboard, type "command prompt", right-click on the application and then click "Run as Administrator". 

**How to clear the ARP cache**

The user would enter the following code, `netsh interface ip delete arpcache`.

**How can you filter a packet capture in Wireshark to view just ARP packets?**

Towards the top of the application, there is a filter bar where the user can enter certain protocols to filter through the capture results. The user would enter `arp` into the search bar and the application would then filter out the network activity to show the user `arp` pings. 

**Any other Wireshark info that is useful**

I found that Wireshark was very user friendly and after a few minutes of getting used to the GUI, I found that it was easy to figure out how the application functioned and how all of the available functions worked. 

**Any issues you ran into and how they were resolved**

I did not run into any issues while doing this lab. 