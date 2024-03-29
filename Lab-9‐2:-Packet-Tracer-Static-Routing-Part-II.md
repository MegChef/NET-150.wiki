**Summary**  
In this lab, we set up our own network and implemented subnetting and static routing. 

**Commands & Instructions**  
First, we had to subnet the network to have enough hosts for each individual network. Then, we were able to static route the network. To do this we had to tell "West Router" that anything from the East Network needs to be sent back to the "East Router". The command would look like this:

On West Router: IP of East Network  Subnet  East Router Port IP

and vise versa

**Problems & Troubleshooting**  
Originally I assumed I would have to declare the networks on the West Router to the West Router but after watching a video it became clear that we just need to make the networks known to routers that aren't directly connected to them.
