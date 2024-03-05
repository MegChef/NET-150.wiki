Summary  
In this lab, we worked on creating subnet masks for a given network address and then created the network within Packet Tracer. 

Commands & Instructions  
The most important thing I learned from this lab is subnetting networks. First, you start by organizing the networks by the number of hosts; from highest to lowest. Based on that number you attach the CIDR notation that can host that number. Note the increment number and add that number to the original given network address. This will give you the next IP address for a different network. Then you can fill out the rest of the table. (Don't forget the Router Network)  

PPC uses the private class B space of 172.16.0.0/16

Here is the table:  
  
| #Hosts | CIDR | Inc. | Network Add | FUHA | LUHA | Broadcast Add |  
| ------ | ---- | ---- | ----------- | ----------- | ------------ | ------------ |
|1200    | /21  | 8    | 172.16.0.0  | 172.16.0.1  | 172.16.7.254 | 172.16.7.255 |
|612     | /22  | 4    | 172.16.8.0  | 172.16.8.1  | 172.16.11.254| 172.16.11.255|
|31      | /26  | 64   | 172.16.12.0 | 172.16.12.1 | 172.16.12.62 | 172.16.12.63 |
|24      | /27  | 32   | 172.16.12.64| 172.16.12.65| 172.16.12.94 | 172.16.12.95 |
|10      | /28  | 16   | 172.16.12.96| 172.16.12.97| 172.16.12.110| 172.16.12.111|
|2       | /30  | 4    |172.16.12.112|172.16.12.113| 172.16.12.114| 172.16.12.115|

Problems & Troubleshooting  
I really struggled to understand how subnetting works. I wasn't sure how the CIDR notation affected the network address. Now I know it affects the amount of usable host addresses. I also had a hard time deciphering where to put these addresses in Packet Tracer.  

- For the Router, find the connection that is attached to a specific network.  
- Then, in the IP config box make the IP the FUHA and then put the netmask of the CIDR notation in the subnet box.  
- Following that, go to the End Devices and in one put the 2nd usable address and the same netmask as the router
- In the other put the LUHA and the same netmask.  

*Make sure that RIP is version 2 and also make sure that you put the first network address into it. 