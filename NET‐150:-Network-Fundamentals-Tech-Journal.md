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

In the lab, it says I have to configure PC0 and PC1 IP address. PC0 Ip4 is "192.168.3.100" and PC1 is "192.168.3.200". After configuration, I accessed the command prompt (click on PC → desktop → command prompt), then I pinged PC1 IP address from PC0 to receive a communication. It was a successful connection (0% loss).

* 9/9/25 - Lab 2-2 - Observing LAN Activity

A MAC address is a 48-bit unique identifier assigned to a device’s network interface for local network communication. It has two parts: the first 3 bytes (OUI) identify the manufacturer, and the last 3 bytes uniquely identify the device.

To get a MAC address, go to the command prompt or PowerShell and "ipconfig /all" and look for "Physical Address". That is your MAC address.

Wireshark is a free tool that captures and analyzes network traffic in real time, helping users troubleshoot issues, study protocols, and detect suspicious activity by filtering and inspecting data packets. 

To use it, simply click on the blue fin, and it automatically displays the packets that are being received on the network you are connected in.

In Wireshark, you can find a specific protocol by using the **Display Filter bar** at the top of the window.

* Lab

In today's lab, I had to ping my virtual machine's IP address gateway and run it through Wireshark to inspect what destination it is going to. I also had to know the physical address (MAC) for my workstation by typing the command "ipconfig /all."

* 9/11/25 Lab 3-1 - ARP Observation

For this lab, I opened Wireshark and started to see multiple IP addresses on the Champlain College workstation computers. To see my IP addressing ping someone else's computer, I had to use the "ping" and "arp -a" commands. The "arp -a" command displays the arp cache in my computer. I then used the "ping" command and picked a number between 100-120 (192.168.1.115). When I pinged that Workstation PC, I opened Wireshark, filtered the search with "arp" and found the 192.168.1.115. This is what the replay message was.
ARP Request Message:

Broadcast: “Who has 192.168.1.115? Tell 192.168.1.119.”

ARP Reply Message:
Point To Point: “192.168.1.115 is at 1c:69:7a:a6:49:4d.”

* 9/16/25 LAB 3-2 - Exploring Broadcast Domains

For today's lab, it was very short since I was unable to ping any of my classmates due to the firewall being turned on, preventing me from injecting into the computers, so we used this IP address, 192.168.1.250. 

But first off, I pinged the Google's public DNS server (8.8.8.8). The source MAC address is (0c:59:9c:f7:de:30) and the destination address is (1c:69:7a:a6:49:00). 

Now for the IP address, I pinged 192.168.1.250 and captured packets on Wireshark. The source MAC address is (0c:59:9c:f7:de:30) and the destination MAC address is (1c:69:7a:a6:49:00).

Part 3 for the lab is impossible to do.

* 9/23/2025 Lab 4-1 Observing ARP in Packet Tracer

For this lab, I configured 4 IP addresses on the LAB computer and observed ARP packets in Cisco Packet Tracer. 

PC0 - 10.10.10.100
PC1 - 10.10.10.101
PC2 - 10.10.10.102
PC3 - 10.10.10.103

ARP - Internet Address  Physical Address      Type
      10.10.10.100      000b.be44.6037        dynamic
      10.10.10.101      0007.ec54.a05d        dynamic
      10.10.10.102      0001.4358.17bc        dynamic
      10.10.10.103      00e0.8f45.9c6d        dynamic
To get the ARP cache, I typed in the command "arp -a". 

* 9/23/2025 Lab 4-2 - Simple Routing Lab

For this lab, I had to configure and observe a simple routed network. Professor Ginter gave us a Packet Tracer file, which included 3 PCs and a router. 

What is a subnet mask?
A subnet mask is a 32-bit number used in TCP/IP networks to define boundaries of a network by separating an IP address into its network and host components.

To configure the default gateway and IP address of the computers, I clicked on each individually and clicked on the "config" tab.

IP address and subnet mask configuration:

Switch → config → FastEthernet → "IP Address" "Subnet Mask"

PC0
   IP address: 192.168.1.10
   Subnet Mask: 255.255.255.0
PC1
   IP address: 192.168.2.20
   Subnet Mask: 255.255.255.0
PC2
   IP address: 192.168.3.30
   Subnet Mask: 255.255.255.0

Default Gateway configuration: 

Any PC → Config → Settings → "Gateway"

Once all that was configured successfully, I went to the "simulation" tab, which is on the bottom right of Cisco Packet Tracer. To make the readings simpler, I clicked on "edit filters," "Show all/None," and clicked on "ICMP". I successfully received packets from the 3 computers. 

* 9/26/2025 Lab 4-3 Simple 2-Network Packet Tracer Lab

For this lab, build and observe a simple network with 2 goals:
* Observe the role of the router
* Identify the impact of each as its own Broadcast Domain

I set up 1 laptop, 2 switches (different names), 1 router, and 1 server.

The laptop is called "Foster laptop". One switch is called the Foster switch, the router is called the CNCS router, the second switch is called the Skiff Switch, and the server is called the Skiff server.

These devices were all connected to the router, but have different Ethernet names (FastEthernet0 and FastEthernet 1). For the router to receive packets, both Ethernet ports must be turned on. After that, I had to assign IP addresses to both switches.

Foster Switch: 192.168.3.1 
Skiff Switch: 192.168.1.1 

Laptop and Server IP address and default gateway.

Laptop:
IP address: 192.168.3.20
Default Gateway: 192.168.3.1

Server:
IP address: 192.168.1.40 
Default Gateway: 192.168.1.1 

I went onto the laptop and pinged the server. I received 3 packets, but one failed. Which is a successful ping.

To check on the traffic analysis from the server to the laptop, I opened up the simulation (bottom right corner) and went back to the laptop. From there, I opened up the web browser and put in the server's IP address. A packet was received! Or an HTTP packet was received. 

To save a router's config, click on the router, and there should be an "NVRAM" and click on save. To make sure it saved it, I turned off and on the router by going to the "physical" tab. It successfully saved, and when the router turned on, packets were still being received.

* 10/1/2025 Lab 5-1 - Routing Lab

For this lab, I was tasked to connect to a router and ping a computer from the other end.

Computer A or Computer HELLO! was connected to the switch using a straight-through cable, while Computer B or Computer Ping Me was connected to the router through a crossover cable. 

What is the difference between a straight-through and crossover cable?

A straight-through cable connects different network devices, like a computer to a switch, with the same pin-to-pin wiring on both ends, while a crossover cable connects similar devices, such as two computers, by swapping to transmit and receive wire pairs at each end, allowing them to communicate directly.

Tech Journal Entry: How I Connected to a Router

To connect to the router in Packet Tracer, I first added the necessary network modules (PT-ROUTER-NM-1CFE x3) to provide FastEthernet interfaces. I then used a copper straight-through cables to connect the router interfaces to switches and end devices (computers). After successfully wiring, I accessed the router's CLI tab and entered configuration mode using the "enable" and "configure terminal" commands. From there, I assigned IP addresses and subnet masks (always automatic, but does not give you the desired subnet mask) to each FastEthernet interface and activated from with the "no shutdown" command. Once all interfaces were up, I could connect PCs to the router indirectly through switches/hubs, set their default gateways to the router's interface IP's, and verify connectivity by using the "ping" command.

10/13/2025 - Lab 6-2 - Classful Subnetting

This lab involved creating a three router network (Joyce, Foster, and Skiff) using classful /27 subnetting and RIP version 2 routing. I configured each LAN, set up serial connections between routers, and used PDUs and pings to verify connectivity. 

The biggest challenge I faced was with the Foster network, which refused to pass traffic even though all IP addresses, subnet masks, and gateways appeared correct. After extensive troubleshooting, I found that the Foster router’s LAN interface had been configured on the wrong physical port, the IP was applied to Gig0/0/0 while the cable was plugged into Gig0/1/0. Even after fixing that, my PDUs still did not succeed.

10/13/2025 Lab 7.1 VLSM - Deliverables 2 & 3

For Lab 7-1, I struggled and ultimately failed because I made a series of setup mistakes in Packet Tracer. The most challenging parts of the previous and the last few labs were having to make an IP, subnet masks, etc. I was not always the best at numbers as that is my difficulty. This lab and probably future labs to come will be near impossible for me to do. 

11/26/2025 Lab 10-1 Packet Tracer - RIP Lab

In this RIP lab, I converted a static-route topology into a dynamic routing topology using RIPv2 on three routers (R1, R2, and R3). After enabling RIPv2 on each router with the version 2 command, I specified each router's directly connected networks using the appropriate network statements. Once that was configured, the routers automatically exchanged routing updates without the need for static routes. To verify this, I used the show ip route command and confirmed that each router successfully learned all LAN networks through RIP. 

11/27/2025 Lab 11-1: VLANs in Packet Tracer Part 1

In this pre-made lab, I had the task of creating VLANs for 9 different PC's and 3 different switches. We used the "trunk" access mode. For creating VLANs, I put in, VLAN 10 ENG, VLAN 20 MKT, VLAN 30, ACT. 

To ping each computer, I had to assign the VLANs to which access port being FastEthernet 0/1 for VLAN 10, FastEthernet 0/2 for VLAN 20, and FastEthernet 0/3 VLAN 30. 

To make it a trunk port, I simply went to GigabitEthernet 0/1 and changed the access port to "Trunk". 