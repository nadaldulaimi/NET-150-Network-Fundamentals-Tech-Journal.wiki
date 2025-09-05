* 8/26/25 Virtual Machine Installation

In this lab, I installed both Windows 10 and Kali Linux Virtual Machines so I could prepare myself for future labs that Professor Ginter will assign us on. For both Virtual Machines, I used Workstation 17 Pro as it is user-friendly and a quite a power VM. In Kali Linux, I used Wireshark, a free and open-source packet analyzer, to see and observe the traffic happening on our private network.

* 8/29/25 Lab 1-1 - Network Connectivity testing

In this lab, I used the Command prompt to test the network connectivity. I used "ipconfig ", "ipconfig /all", and "ping". Those 3 command prompts play different roles for you to identify different packets going through the network.

ipconfig: is a Windows command-line utility that displays your Transmission Control Protocol/Internet Protocol (TCP/IP) network configuration and allows you to refresh DHCP and Domain Name System (DNS) settings

ipconfig /all: is a command in Windows Command Prompt or PowerShell that displays comprehensive network configuration details for all network adapters on your computer, including IP addresses, subnet masks, default gateways, physical (MAC) addresses, and DNS server information

Ping: The ping command is a network utility used to test the reachability of a host on an Internet Protocol (IP) network and to measure the round-trip time for messages sent from the originating host to a destination computer.


* 9/2/25 Lab 1-1 - Network Connectivity testing Pt.2 

I ran the command "tracert" to Google (www.google.com)

As I ran the command "tracert", it gave me the results of 30 hops between me and Google.

I used the "nslookup" command and typed in "bing.com" and it revealed it had 2 IPv4's and IPv6's addresses. 

* 9/5/25 Lab 1-1 - Network Connectivity testing Pt.2 

Finally, I put in Champlain College's domain, "www.champlain.edu". It revealed that it has 1 IPv4 and 2 IPv6 addresses.

* 9/5/25 GINTER SHOULD HAVE BETTER INSTRUCTIONS FOR A INTRODUCTORY CLASS!!!!

Jokes aside, I made an account for Cisco Packet Tracer. Cisco Packet Tracer is a free network simulation software developed by Cisco Systems that allows users to create, design, and experiment with virtual network topologies and device configurations in a risk-free, digital environment.

In the Cisco Packet Tracer, I dragged and dropped 6 PCs and 2 Switches. To connect the PC's to their switches, I used a copper straight-through cable. To connect a switch to a switch, I used a copper corss-over cable. 

In the lab, it says I have to configure PC0 and PC1 IP address. PC0 Ip4 is "192.168.3.100" and PC1 is "192.168.3.200". After configuration, I accessed the command prompt (click on PC -> deskptop -> command prompt), then I pinged PC1 Ip address from PC0 to receive a communication. It was a successful connection (0% loss).
