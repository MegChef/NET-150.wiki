**Summary**  
In this lab, we worked on setting up VLANs within a network without a router.

Goals:
* Demonstrate the need and impact of  VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports  

**Commands & Instructions**  
First, we learned how to create VLANs on the switches. Pick a switch any switch and go to "VLAN Database" under the "Config" tab. You can then add the VLAN number and VLAN name. 

Second, we learned how to configure an interface as an Access port by going into each interface and making sure that there is a tab labeled as "Access" and then changing the VLAN number to match the VLAN connecting to that switch port. 

Lastly, we learned how to configure an interface as a Truck port by going into each GigabitEthernet interface making sure that there is a tab labeled as "Trunk" and then selecting all the VLAN numbers we added to the VLAN database.

It wasn't apart of this lab but...  
I learned how to enter configuration mode for sub-interface Fa0/0.10 and then remove the encapsulation. Then we created an encapsulation without the native and then added the network interface address. 

To do this we had to go to CLI and make sure we were on "Router#" and then 
* config t
* interface FastEthernet0/0.10
* no encapsulation dot1Q 10 native
* encapsulation dot1Q 10
* ip address 192.168.10.1 255.255.255.0

I also learned that you can clear code in command prompt and CLI by selecting all the code you want to remove and then moving it to the page with the network on it. 

**Problems & Troubleshooting**  
Not too many issues with this lab but I originally wasn't sure what each step's purpose was for but I understood as I reached the end of the lab. 
