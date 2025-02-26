Packer - A tool used to compress executable files making it harder to detect by antivirus softwares and reducing size, obfuscating code

Command and Control - A technique used by threat actors to communicate with compromised devices over a network, using the compromised machine to continue to infect more machines 
![image](https://github.com/user-attachments/assets/4d61e1f9-c755-467c-b07d-f063302cb85d)

Batch file - A batch file is a script file in DOS, OS/2 and Microsoft Windows. It consists of a series of commands to be executed by the command-line interpreter, stored in a plain text file.

.MSI - Windows Installer package file used for installing software and updates on Windows operating systems, containing all the necessary information for the installation process, including files to be installed and their installation locations. MSI files are typically opened by double-clicking them, which triggers the Windows Installer program to handle the installation process

TLS certificate - a data file that uses the TLS protocol to encrypt data sent between a browser and a web server, ensuring secure communications and authentication for websites

XSS - Cross site scripting, an attack in which an attacker injects malicious code into vulnerable web applications. XSS does not target the application directly. Instead, XSS targets the users of a web application. The malicious content sent to the web browser often takes the form of a segment of JavaScript, but may also include HTML, Flash, or any other type of code that the browser may execute. The variety of attacks based on XSS is almost limitless, but they commonly include transmitting private data, like cookies or other session information, to the attacker, redirecting the victim to web content controlled by the attacker, or performing other malicious operations on the user’s machine under the guise of the vulnerable site.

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