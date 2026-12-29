# 🛡️ SecureNet Monitor — Network Security & Monitoring Platform

## 🎯 Objective

The main objective of this project is to design and implement a secure network infrastructure using firewall protection, network segmentation, centralized authentication, access control, and intrusion detection.

The project aims to:

🔹 Segment the network into separate security zones to isolate systems and services.

🔹 Control network traffic using pfSense firewall rules.

🔹 Centralize user authentication and account management using Active Directory.

🔹 Apply Group Policy Objects (GPO) to enforce security policies.

🔹 Control access to shared network resources using NTFS and SMB permissions.

🔹 Monitor network traffic and detect suspicious activities using Snort IDS.

🔹 Record security events and user activities for auditing and accountability.

## 🛠️ Technologies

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

### 
<img width="687" height="662" alt="image" src="https://github.com/user-attachments/assets/6a179006-ad15-4a3b-b66e-bb38e044026c" />


## 🔐 Security Features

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

## 📸 Project Screenshots

#  Snort IDS & Monitoring Dashboard


# Active Directory & AAA

<img width="872" height="622" alt="Capture d&#39;écran 2026-11-22 101422" src="https://github.com/user-attachments/assets/2d5fc40a-9254-4ac2-8ce2-dc1e833b1304" />

<img width="1055" height="787" alt="Capture d&#39;écran 2026-11-22 111231" src="https://github.com/user-attachments/assets/c026d769-0e2e-47a2-beff-dfa789984135" />

<img width="1017" height="771" alt="Capture d&#39;écran 2026-11-28 103409" src="https://github.com/user-attachments/assets/d7e60ba4-0cee-49a0-835a-c2afe371eaed" />

<img width="615" height="382" alt="Capture d&#39;écran 2026-11-28 103455" src="https://github.com/user-attachments/assets/0499f73b-752f-44f9-b485-05ffc8e684f7" />

<img width="1030" height="777" alt="Capture d&#39;écran 2026-11-28 103535" src="https://github.com/user-attachments/assets/558d015a-5619-4763-97a7-0393640bf0e6" />

<img width="930" height="732" alt="Capture d&#39;écran 2026-11-28 104138" src="https://github.com/user-attachments/assets/a6b0c92c-a289-4626-a235-b7b00048b146" />

