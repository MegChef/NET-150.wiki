**Summary**  
In this lab, we gathered information on different websites and IP addresses using Wireshark. 

**Commands & Instructions**  
Some commands that I found useful were "ipconfig /all" and "ping". "ipconfig /all" allows you to see detailed information on IP addresses, subnet masks, default gateways, DHCP servers, and DNS servers. "ping" allows you to send and receive packets to an IP address as well as a website. An instruction I found helpful was filtering the packets in Wireshark using ICMP.

**Questions**  
- In this lab, we learned that a MAC address is the address given to a specific device which allows us to identify the device on a network. Its components include the Block ID and the Device ID. The first six characters are the Block ID and the last six are the Device ID.  

- To get a MAC address you can use Wireshark. When you capture ICMP packets you can look underneath the connection type such as "Ethernet II" and you can find the destinations and sources MAC address.  

- Wireshark is a packet analyzer. It keeps track of packets being sent and received. You can use Wireshark by starting a packet capture when pinging a website or IP address.  

- To find a protocol in Wireshark all you have to do is type the protocol into the display filter tool bar and it will filter the packets giving you the packets connected to your protocol.