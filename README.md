🛡️ SecureNet Monitor — Network Security & Monitoring Platform

🎯 Objective

The main objective of this project is to design and implement a secure network infrastructure using firewall protection, network segmentation, centralized authentication, access control, and intrusion detection.

The project aims to:

🔹 Segment the network into separate security zones to isolate systems and services.

🔹 Control network traffic using pfSense firewall rules.

🔹 Centralize user authentication and account management using Active Directory.

🔹 Apply Group Policy Objects (GPO) to enforce security policies.

🔹 Control access to shared network resources using NTFS and SMB permissions.

🔹 Monitor network traffic and detect suspicious activities using Snort IDS.

🔹 Record security events and user activities for auditing and accountability.

🛠️ Technologies

🔥 Network Security & Firewall

🧱 pfSense CE — Firewall configuration, routing, and network traffic filtering.

🌐 VirtualBox — Virtual network infrastructure and virtual machine management.

🔐 Identity & Access Management

🪟 Windows Server 2019 — Active Directory Domain Services and DNS.

🔑 Active Directory — Centralized user and group management.

⚙️ Group Policy (GPO) — Centralized security policy enforcement.

📁 NTFS & SMB — File permissions and network resource sharing.

📋 Windows Event Viewer — Security event logging and auditing.

🛡️ Intrusion Detection & Monitoring

🐧 Ubuntu — Snort IDS hosting environment.

🔍 Snort IDS — Network traffic analysis and suspicious activity detection.

📊 Flask — Web-based dashboard for visualizing security alerts.

🧪 Security Testing

🐉 Kali Linux — Security testing and network scanning.

🔎 Nmap — Network discovery and port scanning.

🏗️ Network Architecture

The infrastructure is divided into three main security zones:

🔵 KALI_NET (192.168.2.0/24) — Security testing environment.

🟢 SERVICES_NET (192.168.1.0/24) — Technical services and Snort IDS.

🔴 VICTIMS_NET (192.168.3.0/24) — Windows Server and Windows client machines.

pfSense acts as the central firewall, controlling communication between the different network zones.

Virtual Machines

Virtual Machine

Role

pfSense CE

Firewall and network segmentation

Windows Server 2019

Active Directory and DNS

Windows 10

Client and resource access testing

Kali Linux

Security testing and Nmap scans

Ubuntu

Snort IDS and Flask dashboard

🔐 Security Features

1. Firewall & Network Segmentation

Configuration of three isolated network zones.

Routing and traffic filtering through pfSense.

Firewall rules to control inter-zone communication.

Network access restrictions.

2. Active Directory & GPO

Creation of the cyber.local domain.

Centralized user and group management.

Password and account lockout policies.

Security policies through GPO.

Guest account and SMBv1 security configuration.

3. AAA — Authentication, Authorization & Accounting

Authentication

User authentication using Active Directory accounts.

Centralized identity management.

Authorization

Security groups and NTFS permissions.

SMB shared folder access control.

Least privilege implementation.

Authorized and denied access tests.

Accounting

Windows security auditing.

Monitoring successful and failed access attempts.

Security event analysis using Event Viewer.

4. Intrusion Detection with Snort

Snort IDS installation and configuration on Ubuntu.

Network traffic monitoring.

Custom detection rules for ICMP traffic and TCP SYN scans.

Security alert collection.

Flask dashboard for alert visualization.

🧪 Testing & Validation

The project includes practical security tests to validate the implemented mechanisms:

🔹 Authentication using Active Directory credentials.

🔹 Authorized access to shared folders.

🔹 Denied access to confidential resources.

🔹 Monitoring user activities through Windows Security logs.

🔹 Network scanning using Nmap.

🔹 Detection of suspicious traffic using Snort.

🔹 Verification of firewall filtering rules through pfSense.
