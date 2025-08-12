 HealthyLife Hospital Capstone Project – Full Network Documentation



Part 1 – Introduction

We completed the NSA630 Capstone Project for HealthyLife Hospital, which required us to design, configure, and deploy a fully functional IT infrastructure. 

Our design incorporated a complex and realistic hospital IT environment involving both physical and virtual components. We used four Cisco routers, four switches, a firewall, and multiple virtualized servers to build the infrastructure. We structured our network around seven VLANs to support different hospital departments: Outpatient, Inpatient, Research, Administration, Guest and IT. Each VLAN was assigned its own subnet, and we implemented Layer 3 routing and segmentation across the network.

To simulate enterprise-level operations, we deployed core services such as Active Directory Domain Services (AD DS), DNS and DHCP. A secondary server was set up as a backup and a RADIUS Server to ensure data redundancy and business continuity. Additionally, we integrated Microsoft 365 for cloud-based email services, allowing us to simulate external email communication using our custom domain.

We implemented security hardening measures across all network devices and endpoints. This included access control lists (ACLs), router and switch security best practices, and end-user device protections. We also introduced high availability protocols like HSRP and EtherChannel to prevent downtime in the event of equipment failure.

Moreover, we developed a front-end web page using pure HTML, CSS, and JavaScript and deployed it on GitHub Pages. This page was linked to a backend Python (Flask) application to simulate appointment scheduling, making our infrastructure interactive and user-friendly. The website is publicly accessible via: https://walidasakor.github.io/Capstone/

All components of the project were rigorously tested, documented, and demonstrated. Through this capstone, we demonstrated our ability to apply theoretical knowledge to a real-world scenario while meeting technical, organizational, and security requirements.



Part 2 – Physical and Logical Topology

1. Physical Topology Design:

We placed four Cisco routers (HealthyLife_RG, RH, RE and Edgerouter_RF) and four switches (HealthyLife_SG, SH, SE and SF) on the rack.

We connected router HealthyLife_RG to Switch HealthyLife_SF, R2 to SW2, R3 to SW3, and R4 to SW4.

We used straight-through cables from PCs and servers to the respective switches.

We used crossover cables to interconnect switches where needed.

We connected the firewall between the Edgerouter and the ISP to secure the edge of our network.



















2. Logical Topology Design:

We created the following VLANs and associated IP address subnets:



We configured trunk ports on switch-to-router and switch-to-switch connections to allow VLAN traffic to flow.





Addressing Table







Page 3 – Device Configuration Steps

1. Switch Configuration:

We accessed each switch using a console cable connected to our PC.

We assigned hostnames to each switch for clarity and documentation.

We configured trunk ports.

We created VLANs and named them.

2. Router Configuration (Router-on-a-Stick):

We configured sub-interfaces on the router’s trunk link:

Example:

interface g0/1.100

 encapsulation dot1Q 100

 ip address 192.168.10.1 255.255.255.0

We repeated this for each VLAN with the corresponding encapsulation ID and IP address.

3. Routing Configuration:

We enabled OSPF routing protocol to allow router communication.

router ospf 10

 network 10.0.0.0 0.0.0.255 area 0

We verified OSPF adjacency using:

show ip ospf neighbor



Page 4 – High Availability & Redundancy

1. EtherChannel Configuration:

We bundled switch interfaces for redundancy and load balancing:

interface range fa0/4 - 5

 channel-group 1 mode active

2. HSRP (FHRP):

We implemented Hot Standby Router Protocol to ensure gateway redundancy:

interface g0/1.100

 standby 1 ip 192.168.10.254

 standby 1 priority 110

 standby 1 preempt

We repeated this for each VLAN using a unique group number.

3. Redundant Uplinks:

We connected each access switch to two routers.

We tested failover scenarios by disabling primary router interfaces and observed automatic failover.



Page 5 – Server Deployment & Service Configuration

1. Active Directory:

We installed Active Directory Domain Services on Windows Server.

We promoted the server to a Domain Controller with domain: healthylife.local

We created Organizational Units (OU) and populated them with user accounts.

2. DNS and DHCP:

We installed the DNS Server role and configured forward and reverse lookup zones.

We installed the DHCP Server role and defined scopes for each VLAN’s subnet.

3. Backup Server:

We installed Windows Server Backup.

We scheduled full backups to a secondary hard disk every 24 hours.



Page 6 – Email Configuration & External Services

1. Microsoft 365 Configuration:

We registered our hospital domain with Microsoft 365.

We created user mailboxes and distribution lists.

We configured DNS records to support mail flow (MX, SPF, DKIM).

2. Testing Mail Flow:

We sent and received test emails between internal and external addresses.

We verified connectivity using Test-Mailflow and nslookup tools.



Page 7 – Network Security & Hardening

1. Device Hardening:

We disabled unused ports on switches and routers.

We configured encrypted remote access (SSH) and disabled Telnet.

2. Firewall Configuration:

We configured basic firewall rules to allow HTTP, HTTPS, SMTP, and block all other unsolicited traffic.

We tested rules by simulating port scans.

3. Endpoint Protection:

We enabled Windows Defender on all virtual machines.

We configured firewall rules on servers and user devices.



Page 8 – Monitoring & Troubleshooting

1. Monitoring Tools:

We used show, ping, and traceroute commands for diagnostics.

We reviewed logs on switches, routers, and servers for anomalies.

2. SNMP & Alerts:

We enabled SNMP on all network devices.

We planned to implement Zabbix or PRTG for long-term monitoring.





Page 9 – Documentation & Backups

1. Running Configs:

We saved the final running-configs of each router and switch.

We backed up configurations to a centralized repository.

2. Diagrams & IP Tables:

We documented physical and logical topologies.

We maintained a master spreadsheet of IP assignments.



### Page 10 – Final Testing, Web Design & Conclusion

1. Final Testing:

We conducted an extensive and structured final testing phase to ensure the reliability, security, and functionality of the entire IT infrastructure.

We began by testing basic end-to-end connectivity. We pinged default gateways from various end devices across all VLANs and confirmed successful communication across the subnets.

We verified the accuracy of inter-VLAN routing by accessing services and resources located in different VLANs. For example, we connected a device in the Outpatient VLAN to the web server located in the IT VLAN and confirmed packet delivery.

We confirmed the DHCP scope delivery and renewal by releasing and renewing IP addresses on different client machines. Each device received an IP address within the correct VLAN subnet.

We validated HSRP (Hot Standby Router Protocol) failover by intentionally shutting down the active router interface. We monitored traffic continuity and confirmed that the standby router assumed the virtual IP address with no packet loss.

We tested EtherChannel by disabling one of the physical interfaces forming the bundle between switches. Network traffic continued without interruption, proving that our Layer 2 redundancy was correctly configured.

We performed DNS resolution tests by using the nslookup command to ensure internal and external domain names were resolved correctly.

We logged in with test Active Directory accounts from machines in different VLANs to verify domain join status and GPO applications.

We tested reverse DNS lookups to ensure the PTR records were appropriately configured in our internal DNS zone.

We used the Microsoft 365 platform to send and receive emails with test accounts. We validated mail routing, domain resolution, and message delivery timing.

We simulated firewall attacks and port scans using nmap to observe whether only allowed services and ports were accessible. The firewall blocked unauthorized attempts as configured.

We reviewed router and switch logs to ensure state changes and protocol events (e.g., HSRP transitions, interface changes) were correctly recorded and timestamped.

We used tools like traceroute, ipconfig, netstat, and ping to check path reliability, address assignments, and port usage from the client-side perspective.

We verified overall system stability by conducting these tests over extended periods and during simulated failures to evaluate resilience and uptime.

This comprehensive testing phase allowed us to validate every aspect of our hospital network infrastructure; from routing and switching to server operations, security protocols, and service availability. By the end of testing, we were confident that the environment was production-ready and met all critical operational and security requirements for a hospital setting.

2. Web Design Component:

We developed and launched a hospital homepage using pure HTML, CSS, and JavaScript.

We created a backend system using Python (Flask) to process appointment bookings.

We hosted the front-end component on GitHub Pages.

The website is accessible via: https://walidasakor.github.io/Capstone/

3. Web Development Steps:

We wrote the base layout using HTML elements for structure and form fields.

We applied custom styles using CSS to define layout responsiveness, spacing, and colors.

We implemented dynamic form validation and animations with JavaScript.

We built a simple Python Flask application to simulate data capture and form handling (executed in a local environment).

We integrated both front-end and back-end and tested them locally before deployment.

We committed the front-end files to GitHub and enabled GitHub Pages for live hosting.

We validated the user interface for responsiveness on mobile and desktop devices.



4. Presentation:

We compiled a PowerPoint presentation with detailed slides on topology, addressing, VLANs, server configuration, and redundancy.

We demonstrated live failover, server access, and web functionality during the Q&A session.

We individually answered questions on routing, firewall rules, and Active Directory.

5. Lessons Learned:

We experienced real-world scenarios in designing, deploying, and maintaining a hospital-grade network.

We understood the need for secure credential management, device hardening, and backups.

We saw the importance of redundant paths and services to maintain availability in critical health infrastructure.



