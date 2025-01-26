
A brief (one sentence) summary describing what you did in the lab.
The lab consisted of pinging an address in terminal and recording the activity in Wireshark, finding the specific packets using the ICMP filter

Any commands or instructions that you found useful and will need to use again in the future.
Sifting through the Wireshark logs using a specific protocol related to the pinging was very helpful, specifically icmp protocol was used

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
none really, only trouble I ran into was fumbling around trying to figure out my NIC mac address

What is a MAC address and what are its components?
A mac address is a unique identifier for a device on a network, a 12 digit hexadecimal number written in pairs, including the OUI (Organizational Unique Identifier), and the individual device identifier.

How to get a MAC address.
how to find it is looking in a device's system settings, however how to get one is less complicated as a device's mac address is assigned by the device manufacturer 

What is Wireshark and how to use it. 
Wireshark is a network analyzer that captures and analyzes network traffic to diagnose network issues, detect vulnerabilities, and understand how applications communicate across networks. Using it is as simple as opening it, choosing which network interface to capture from, and starting the capture

How to find a protocol in Wireshark.
You can find specific protocols in Wireshark by using the display filter toolbar to search for specific protocols, typing the name of the protocol into the bar and applying the filter pressing enter
