Secure Enterprise Network Design — Cisco Packet Tracer

A network security project built as part of MSc Cyber Security at the University of Warwick (WMG). Designed and implemented a secure enterprise network for a 160-host architectural firm across five departments using Cisco Packet Tracer.

The Brief

Design a secure network for DesX Zolutions Ltd with five departments, each with different access requirements, all within the 192.168.10.0/24 address space. No VLANs — segmentation achieved entirely through subnetting and Zone-Based Policy Firewall.

What Was Implemented-

VLSM subnetting across five departmental subnets sized to host requirements

Zone-Based Policy Firewall with three zones: Internal, DMZ, Internet

Extended ACLs for inter-departmental access control

Centralised AAA authentication using TACACS+ with SSH for remote access

OSPF dynamic routing with RIP v2 as fallback

DHCP server for dynamic IP assignment across all subnets

Web and email servers isolated in a DMZ

WPA2-PSK wireless access points per department

Full device hardening on all routers and switches
