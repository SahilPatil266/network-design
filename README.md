
Secure Network Design — DesX Zolutions Ltd

A Cisco Packet Tracer network security project designed and implemented as part of MSc Cyber Security at the University of Warwick (WMG). The project simulates a real-world enterprise network design brief: secure a 160-host office network for a fast-growing architectural firm, with five departments, strict inter-departmental access controls, and a DMZ for public-facing services.
This is the kind of work a Junior Network Security Engineer or Infrastructure Security Engineer would contribute to when designing a segmented enterprise network from scratch.

Scenario: 
DesX Zolutions Ltd required a secure internal network for 160 employees across five departments with different access requirements. The core engineering challenge was enforcing strict inter-departmental access controls without VLANs — using subnetting and Zone-Based Policy Firewall exclusively — while keeping the entire network within the 192.168.10.0/24 address space.

What Was Built
Network topology: Multi-star topology with three core routers — Router1 handling all departmental traffic, Router2 hosting internal services, and a dedicated ZPF Router at the network edge connecting the DMZ and simulated internet.
Two security zones:

Internal zone — all departments, DHCP server, AAA server, conference room
DMZ — web server and email server, isolated from the internal network

Five departmental subnets sized precisely to host requirements using VLSM within 192.168.10.0/24.

IP Addressing Scheme
DepartmentNetwork AddressSubnet MaskHostsDesign192.168.10.0/26255.255.255.19255Project Management192.168.10.64/26255.255.255.19240Finance192.168.10.128/27255.255.255.22430Human Resources192.168.10.160/27255.255.255.22425IT192.168.10.192/28255.255.255.24010DMZ192.168.10.248/29255.255.255.248Web + Email servers

Security Controls Implemented
Zone-Based Policy Firewall (ZPF)
Three zones defined: INTERNAL, DMZ, INTERNET. Policies enforce:

Internal network can access DMZ and internet freely
Internet can only send HTTP, HTTPS, SMTP, and POP3 to the DMZ — no ICMP, no internal access
DMZ cannot initiate traffic to either the internal network or the internet
All undefined zone pairs deny traffic by default

Access Control Lists (ACLs)
Extended ACLs placed close to source interfaces enforce inter-departmental access rules. IT department has unrestricted internal access. All other departments follow the client's access matrix — for example Finance can only reach Project Management, HR is isolated from all other departments.
AAA with TACACS+
Centralised AAA server at 192.168.10.234 using TACACS+ rather than RADIUS because TACACS+ encrypts the full payload rather than just the password, and uses TCP for reliable delivery. SSH enforced for all remote administrative access to routers. Local AAA configured as fallback to prevent administrative lockout if the AAA server becomes unreachable.
Wireless Security
Each department has a dedicated wireless access point configured with WPA2-PSK and AES encryption, isolated to its departmental subnet.
Device Hardening
All network devices configured with hostnames, console passwords, VTY passwords, enable secrets, banner messages, domain lookup disabled, and all passwords encrypted via service password-encryption.
Routing
OSPF configured as primary dynamic routing protocol across all routers for scalability and automatic route convergence. RIP v2 configured as fallback routing after OSPF encountered convergence issues with certain subnet combinations.
DHCP
Centralised DHCP server at 192.168.10.226 with separate address pools per departmental subnet.
Servers

Web server at 192.168.10.250 in DMZ hosting internal web applications
Email server at 192.168.10.251 in DMZ handling internal and external communications
Internet connectivity simulated via external router at 8.10.1.0/24


Key Design Decisions
Subnetting over VLANs — The brief required logical segmentation without VLANs. VLSM within 192.168.10.0/24 was used to size each subnet precisely to departmental host requirements, minimising address waste within a constrained /24 space.
Dedicated ZPF router — The primary routers (CGR 1240) did not support Zone-Based Policy Firewall. A separate ZPF-capable router was added at the network edge to implement firewall policies without replacing existing hardware, though this adds cost.
TACACS+ over RADIUS — Full payload encryption and TCP reliability make TACACS+ more appropriate for device administration in an enterprise context.
DMZ isolation — Web and email servers placed in a dedicated DMZ subnet so that any internet-facing compromise cannot reach internal hosts. No outbound traffic allowed from DMZ by default.

Limitations and Production Considerations
The 192.168.10.0/24 constraint left limited IP space for expansion. A second range such as 192.168.20.0/24 would be needed for significant growth. Running both OSPF and RIP simultaneously is not best practice in production — OSPF alone with proper area configuration would be preferable. The additional ZPF router adds hardware cost that would ideally be avoided by selecting routers with native ZPF support.

Tools Used
Cisco Packet Tracer — network simulation and configuration
Cisco IOS — router and switch configuration

How to Open
Download the .pkt file and open it in Cisco Packet Tracer version 8.0 or above. All device passwords are documented in the report for marker access.
