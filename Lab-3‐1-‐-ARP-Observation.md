**Summary**  
In this lab, we focused on how ARP is used within LAN. We pinged our neighbors as well as Google's Public DNS server and watched what we received back. 

**Commands & Instructions**  
New commands we learned were “arp -d” and "netsh interface ip delete arpcache"

**Problems & Troubleshooting**  
An issue I ran into was when I tried to ARP request the MAC address for the Google DNS server I only received the default gateways to things on my local network because I do not have access to Google. 

**Questions**  
Make sure to document among other things, how to dump your ARP cache in Linux (see videos from module 2) in Linux.  Make sure to reflect on this exercise as well.  
- While this command was not listed within this lab through research I found "sudo ip -s -s neigh flush all" allows you to clear the full ARP cache. I thought this exercise was very useful and it was interesting to see how different commands in different VMs can do similar things. I also enjoyed pinging my neighbors. 
