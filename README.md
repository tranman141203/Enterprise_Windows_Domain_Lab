🖥 Enterprise Windows Domain Lab

📌 Overview



This project simulates a small enterprise Windows domain environment using Windows Server 2022 and Windows 10.



The lab demonstrates:



Active Directory Domain Services (AD DS)



DNS \& DHCP configuration



Organizational Unit (OU) design



User \& Group management



Group Policy Object (GPO) deployment



File Server configuration



Share vs NTFS permission model



Basic troubleshooting scenarios



🏗 Lab Architecture



Environment



1 × Windows Server 2022 (DC01)



1 × Windows 10 Client



Domain: corp.local



Network: 192.168.10.0/24



Server Roles



AD DS



DNS



DHCP



File Server (Dept Share)



Network Diagram available in /Screenshots/network-diagram.png



🔐 Active Directory Design

OU Structure

Corp

&nbsp;├── Users

&nbsp;├── Groups

&nbsp;├── Servers

&nbsp;├── Workstations

&nbsp;├── HR

&nbsp;├── Finance

&nbsp;└── IT

Security Groups



GG\_HR



GG\_Finance



GG\_IT



Users are assigned to groups based on department following group-based access control best practices.



📂 File Server \& Permission Model



Shared folder:



D:\\Shares\\Dept



Subfolders:



HR



Finance



IT



Share Permission

Domain Users = Change

NTFS Permissions

Folder	HR	Finance	IT

HR	Modify	Denied	Denied

Finance	Denied	Modify	Denied

IT	Denied	Denied	Modify



This lab demonstrates how effective permissions = Share ∩ NTFS.



⚙ Group Policy Configuration



Password Policy (minimum length, complexity)



Account Lockout Policy



Workstation baseline restrictions



Network drive mapping via GPO



Commands used for validation:



gpupdate /force

gpresult /r

🔎 Troubleshooting Scenarios



Common issues simulated and resolved:



Client unable to join domain → DNS misconfiguration



GPO not applying → Incorrect OU linkage



Access denied on shared folder → NTFS or Share mismatch



Domain resolution failure → DNS not pointing to DC



🎯 Key Takeaways



Importance of DNS in Active Directory environments



Proper OU and group-based access design



Interaction between Share and NTFS permissions



Practical GPO deployment and validation



Basic enterprise-style Windows infrastructure setup



🚀 Future Improvements



Implement PowerShell automation for user provisioning



Separate File Server from Domain Controller



Configure Access-Based Enumeration (ABE)



Add auditing \& logging



📎 Author



Self-built home lab project for hands-on enterprise Windows infrastructure practice.

