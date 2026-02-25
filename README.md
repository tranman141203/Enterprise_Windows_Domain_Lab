# 🖥 Enterprise Windows Domain Lab

## 📌 Overview

This project simulates a small enterprise Windows domain environment using Windows Server 2022 and Windows 10.

The lab demonstrates:

- Active Directory Domain Services (AD DS)
- DNS & DHCP configuration
- Organizational Unit (OU) design
- User & Group management
- Group Policy Object (GPO) deployment
- File Server configuration
- Share vs NTFS permission model
- Basic troubleshooting scenarios

---

## 🏗 Lab Architecture

### Environment

- 1 × Windows Server 2022 (DC01)
- 1 × Windows 10 Client
- Domain: `corp.local`
- Network: `192.168.10.0/24`

### Server Roles

- AD DS
- DNS
- DHCP
- File Server (Dept Share)

---

## 📊 Network Diagram

![Network Diagram](Screenshots/network-diagram.png)

---

## 🔐 Active Directory Design

### OU Structure

```
Corp
 ├── Users
 ├── Groups
 ├── Servers
 ├── Workstations
 ├── HR
 ├── Finance
 └── IT
```

### Security Groups

- GG_HR
- GG_Finance
- GG_IT

---

## 📂 File Server & Permission Model

### Shared Folder

```
D:\Shares\Dept
```

### Share Permission

```
Domain Users = Change
```

### NTFS Permission Matrix

| Folder   | HR     | Finance | IT     |
|----------|--------|---------|--------|
| HR       | Modify | Denied  | Denied |
| Finance  | Denied | Modify  | Denied |
| IT       | Denied | Denied  | Modify |

> Effective Permission = Share Permission ∩ NTFS Permission

---

## ⚙ Group Policy Configuration

- Password Policy
- Account Lockout Policy
- Workstation baseline restrictions
- Network drive mapping via GPO

### Validation

```bash
gpupdate /force
gpresult /r
```

---

## 🔎 Troubleshooting Scenarios

- Domain join failure → DNS misconfiguration
- GPO not applying → Incorrect OU linkage
- Access denied → NTFS or Share mismatch
- DNS resolution failure → Client DNS not pointing to DC

---

## 🎯 Key Takeaways

- Importance of DNS in AD
- Proper OU and group design
- Share vs NTFS interaction
- Practical GPO validation

---

## 🚀 Future Improvements

- PowerShell automation
- Separate File Server
- Access-Based Enumeration (ABE)
- Enable auditing

---

## 👤 Author

Self-built home lab project for hands-on enterprise Windows infrastructure practice.
