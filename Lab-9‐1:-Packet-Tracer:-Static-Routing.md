**Summary**  
In this lab, we worked on configuring static routes between a preset network.

**Commands & Intructions**  
The major command we learned was "ip route *IP address*    *subnet mask*    *router port ip address*". You can go to a router, then go to static, then CLI, then you should see "Router(config)#", then you use the command. 

**Problems & Troubleshooting**  
A problem I had was understanding the pattern that was being used to static route each network to each other. I realized it was like RIP just with some extra steps so I had to make the networks known to the routers. 

Now I know you want to static route to the router that connects each of the other routers so they can recognize each other. Static routing is used to tell another network that anything that it gets and doesn't know what to do with it sends to the network that does know what to do with it. 