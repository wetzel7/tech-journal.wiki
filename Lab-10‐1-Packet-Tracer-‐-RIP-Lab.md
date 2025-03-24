Configuring Routers in Cisco 

Configuring RIP involves 
Enabling it on the router and, declaring which of the directly connected networks should be advertised
Here is the configuration for R2 in our example:
From "config" mode type:
router rip
This will now put you in "router config mode"
Then specify the version with
version 2
And then specify the networks directly connected to Router 2
network 192.168.30.0
network 10.10.20.0
Thats it!
Repeat Step 2 for R1 and R3
Make sure to update the network statements to specify the correct networks for those routers!