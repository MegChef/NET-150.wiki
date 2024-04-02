**Summary**  
In this lab, we worked with RIPv2 between a pre-established network.

**Commands & Instructions**  

To configure RIPv2 on Cisco: 
* You need to first pick a router. Then, you'll want to go to CLI. 
* From there, you will type "enable" => "Router#". 
* Next, you'll want to type, "configure terminal" => "Router(config)#". 
* Now type, "router rip" => "Router(config-router)#"
* Finally, type, "version 2"

To add networks to RIP:
* You need to first pick a router. Then, you'll want to go to CLI. 
* From there, you will type "enable" => "Router#". 
* Next, you'll want to type, "configure terminal" => "Router(config)#". 
* Now type, "router rip" => "Router(config-router)#"
* Now you will be able to enter any networks that need to be recognized. 

**Problems & Troubleshooting**  
The only issue I had was every time I tried to enter a certain network it would auto-correct to a different network address. I realized that it was doing that to encompass all the network addresses that shared the same beginning.  
i.e. 10.10.20.0 and 10.10.10.0 => 10.0.0.0