**Summary**  
In this lab, we worked on connecting switches and PCs to a router as well as sniffing packets passed between the network.  

**Commands & Instructions**  
Important things I would like to include are:
- When labeling the default gateway address the last digit can't be 0
- For PCs connected to each other they have to have the same default gateway 
- You can make up your own default gateway address and IP addresses in Packet Tracer. It is good to try and keep them close in range.  
Ex: 192.168.1.1, 193.169.2.1, 194.170.3.1  

**Problems & Troubleshooting**  
A problem I ran into was connecting the sniffer to the switch and hub. To fix this instead of using a copper straight-through cable you need to use a copper cross-over cable.  

**Questions**  
How did you connect to a router?  
- To connect to the router I had to add an extra PT-ROUTER-NM-1CFE module to the switch. The switch didn't have enough modules originally to connect to the router. 
- I also had to add each default gateway address into the IP address section under each interface in the router.