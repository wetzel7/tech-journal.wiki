Packer - A tool used to compress executable files making it harder to detect by antivirus softwares and reducing size, obfuscating code

Command and Control - A technique used by threat actors to communicate with compromised devices over a network, using the compromised machine to continue to infect more machines 
![image](https://github.com/user-attachments/assets/4d61e1f9-c755-467c-b07d-f063302cb85d)

Batch file - A batch file is a script file in DOS, OS/2 and Microsoft Windows. It consists of a series of commands to be executed by the command-line interpreter, stored in a plain text file.

.MSI - Windows Installer package file used for installing software and updates on Windows operating systems, containing all the necessary information for the installation process, including files to be installed and their installation locations. MSI files are typically opened by double-clicking them, which triggers the Windows Installer program to handle the installation process

TLS certificate - a data file that uses the TLS protocol to encrypt data sent between a browser and a web server, ensuring secure communications and authentication for websites

XSS - Cross site scripting, an attack in which an attacker injects malicious code into vulnerable web applications. XSS does not target the application directly. Instead, XSS targets the users of a web application. The malicious content sent to the web browser often takes the form of a segment of JavaScript, but may also include HTML, Flash, or any other type of code that the browser may execute. The variety of attacks based on XSS is almost limitless, but they commonly include transmitting private data, like cookies or other session information, to the attacker, redirecting the victim to web content controlled by the attacker, or performing other malicious operations on the user’s machine under the guise of the vulnerable site.

Types of XSS
Reflected XSS - Reflected XSS is a form of XSS that involves an application reflecting malicious code received from an HTTP request. A victim can click on a website URL that has encoded a message in the URL's parameters, it can lead the unsanitized input from the URL parameter to have the victim attacked by the attackers malicious script running from the simple link with some parameters added. Whenever a user visits the page from that link, the attacker’s script executes leaving them vulnerable.
![image](https://github.com/user-attachments/assets/ec547b49-140f-4746-96ad-0ae7942a8cb8)

Stored/Persistent XSS - Stored XSS involves an application receiving data from a malicious source and storing that malicious data for use in later HTTP responses. Any untrusted source such as comments on a webpage if the input is unsanitized can lead to this attack, as the page stores the input to be later loaded onto another user’s request and the malicious script is executed and allows the attacker to take control of a users session for example.

DOM-based XSS - A hybrid of the two attack methods, the DOM based XSS attack is initiated by the attacker crafting a URL containing a malicious string and sending it to the victim. Clicking the link, the web page loads as normal not including the malicious string, then once the legitimate code has executed, the malicious code takes place and executes by being contained in the malicious URL the victim has clicked on, subjecting them to the threat actors intentions
![image](https://github.com/user-attachments/assets/d9d84063-2667-4fff-8977-fa7c8726f40a)

Ransomware - The practice of selling someone's data back to them after encrypting it without their consent, a type of malware which prevents you from accessing your device and the data stored on it, usually by encrypting your files. A criminal group will then demand a ransom in exchange for decryption.

Output encoding - One of the most effective ways to prevent XSS attacks is to apply output encoding to any user-supplied or untrusted data that is displayed on the web page. Output encoding is the process of transforming data into a safe format that does not interfere with the intended functionality or appearance of the web page.

Escape functions - In web development and content management systems like WordPress, escaping user data is crucial for security reasons. Functions like esc_attr(), esc_html(), and esc_url() are used to sanitize and escape user input to prevent security vulnerabilities such as XSS

DOM (Document Object Model) - interface that's treats HTML or XML documents as a tree structure where each node is an object representing a portion of the document

![image](https://github.com/user-attachments/assets/9fd88586-396d-461b-9ffa-3b21ad1ecdc9)

HTML sanitization - HTML sanitization is the process of scanning an HTML document and producing a new HTML document that only keeps whatever tags and attributes designated as safe, preventing the execution of cross site scripting by removing the undesirable executing portion of an HTML 

XSS Sinks - places where user-controlled input is inserted into a webpage. A sink can either be a "safe" sink or a "dangerous" sink.

Safe Sinks - https://medium.com/@fath3ad.22/understanding-dom-based-xss-sources-and-sinks-c17ae4bc7455 - XSS sinks are places where variables are placed into your webpage, safe sinks are when the sink where variables are placed are stripped of their code attribute and are only displayed as text, whereas a regular sink would execute the code

Safe Sinks - These are places where user input is displayed as plain text or is otherwise sanitized before being inserted into the page. For example, if input is displayed inside an HTML element such as <div> or <span>, and the input is escaped properly, it will not be executed as code, even if it contains JavaScript or HTML tags. In these cases, any potentially dangerous code is not executed.

Dangerous (Regular) Sinks - These are places where the user input is directly inserted into the DOM in a way that can lead to code execution. For example, if input is placed inside a <script> tag, an onclick attribute, or any other part of the page where it is interpreted as code, the user input could execute malicious scripts, leading to an XSS attack.

Defense in depth - refers to layered defenses and several mitigating factors on each layer, leading to more chances to detect attacks as they attempts to penetrate each layer. 

AppLocker - helps you control which apps and files users can run. These include executable files, scripts, Windows Installer files, dynamic-link libraries (DLLs), packaged apps, and packaged app installers. 

Ping Sweep - A ping sweep (also known as an ICMP sweep) is a basic network scanning technique used to determine which of a range of IP addresses map to live hosts 

IPv4 Address Classes - Class A, Class B, Class C, Class D, Class E
![image](https://github.com/user-attachments/assets/cf41423e-051e-4060-96f6-3f3ee2d0609e)

Loopback - Only a single address is used, all other addresses are reserved but loop back to the local host

Link-Local Addresses - IPv4 addresses that are only used for communication between a logical division of the network or in the broadcast domain to which the host is not connected
![image](https://github.com/user-attachments/assets/1baa22b4-fe09-4575-b6ce-837b5ee9c9ae)

Private Address Space - Class A, 10.0.0.0 to 10.255.255.255, Class B, 172.16.0.0 to 172.31.255.255, Class C, 192.168.0.0 to 192.168.255.255

Default Subnet Masks - Class A, 255.0.0.0, Class B, 255.255.0.0, Class C, 255.255.255.0 

IPv4 - Internet protocol version v4 is the most widely used system for identifying devices on a network, using a set of four numbers separated by periods to give each device a unique address. Each address consists of 32 bits grouped into four octets/bytes, and each octet can represent 256 numbers ranging from 0 to 255 being represented in decimal format.
![image](https://github.com/user-attachments/assets/6f3a2d7d-9dae-4d85-a099-c28b47fa4cd1)

IPv6 - Meant to work in cooperation with IPv4, IPv6 is the next generation internet protocol address standard. IPv4, running out of addresses with the number of devices being used, IPv6 is being deployed to meet the need for more internet addresses, using 128 bit address space it allows for many more than IPv4's 32 bit address format
![image](https://github.com/user-attachments/assets/5de9935d-8bd7-47d0-b106-0f678fc58bb6)

DORA - DORA is a DHCP process that stands for Discover Offer Request Acknowledge
> DHCP client sends out a DHCP discover message to find the DHCP server, a layer 2 and 3 broadcast
>
> DHCP server receives the DHCP discover message from the client and sends back the DHCP offer message with an IP address lease 
>
> DHCP client receives the offer and replies with a DHCP request message, telling the server its fine with the IP address, please allocate it to me
>
> DHCP acknowledgement message is the last message, sent by the server to the DHCP client, giving the DHCP client the IP address

Slaac - Stands for Stateless Address Autoconfiguration and the name pretty much explains what it does. It is a mechanism that enables each host on the network to auto-configure a unique IPv6 address without any device keeping track of which address is assigned to which node.
> Router Advertisement (RA): Routers periodically send out Router Advertisement messages to announce the network’s presence and provide information like the network prefix.
>
> Address Generation: A device uses the network prefix from the RA and combines it with a unique identifier (often generated from its MAC address or random value) to create its own IPv6 address.
>
> Duplicate Address Detection (DAD): The device checks to make sure the generated address is unique on the network. If no conflict is found, the device uses the address.
>
> No DHCP Needed: Unlike IPv4, there is no need for a central DHCP server to assign addresses.

CIDR - Classless inter-domain routing / supernetting is a method of assigning IP addresses that improves the efficiency of address distribution and replaces the previous system based on class A, B, and C, networks. The core of CIDR is variable length subnet masking, allowing network admins to divide IP address space into subnets of different sizes, each subnet containing a specific number of hosts, determined by how many IP addresses it can hold.

Public Addressing - Public IP addresses are IP addresses used to communicate outside of the network, connected and discoverable by the internet

Private Addressing - Private IP addresses are a system of IP addresses that are used to communicate in the same network, using a private IP data/information can be sent or received within the same network

Broadcast Address - A broadcast is any message or data sent to all hosts in a network, a broadcast address is a network address used to transmit to all devices connected to a network. Broadcasts allow information and services to be transmitted to all devices and components on a network without the need to know their individual IP addresses.

Network Address - A network address is any logical or physical address that uniquely distinguishes a network node or device over a computer or telecommunications network. It is a numeric/symbolic number or address that is assigned to any device that seeks access to or is part of a network.

Hosts - a specific network node that is assigned a network layer host address

Network Class - Network Classes refer to an early class system of networks that divided networks by size into Class A, B, and C. The amount of IP combinations goes from largest to smallest, class A having the most and C having the least.
> Class A - Large sized organizations, 16,777,216 hosts
> 
> Class B -  Medium sized organizations, 65,536 hosts
> 
> Class C - Small sized organizations, 256 hosts

DHCP - Network Protocol used to automate the process of assigning IP addresses and other network configuration things to devices on a network

Unicast - A term to describe communication between one point to another point, one packet from a single source to a specified destination

Broadcast - A term used to describe communication where a piece of information is sent from one point to all other points, one sender but all connected receivers receive the data sent by the one sender

Multicast - A term used to describe communication where a piece of information is sent from one or more points to a set of other points, in this case one or more senders and the information is distributed to a set of receivers

Windows Active Directory - Windows Active Directory is a database and set of services that allows connecting users with the network resources they require to complete their work. Active Directory is used to manage devices, users, domains, and objects in a network, leading organizations to use it for access and identity management utilities. 

Headless Architecture - Headless architecture is a software development concept where the frontend (user interface – UI) is separated from the backend (business logic) layer of the website. This decoupling allows for better customization, faster development, and a much quicker time-to-market for businesses.

Forest - A Forest in relation to an active directory is the top most container/organizer of the configuration, containing the domains, users, computers, and group policies.