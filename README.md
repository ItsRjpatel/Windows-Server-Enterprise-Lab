# Windows Server Enterprise Lab

**Hands-on Windows Server administration lab demonstrating Active Directory, Domain Controllers, DNS, DHCP, File Services, NTFS/Share Permissions, IIS and virtualization.**

> **Note:** This repository documents hands-on lab and training work. It does not represent production administrative access.

## 1. Project Overview
This repository serves as technical documentation of my practical lab training in Windows Server Administration. It demonstrates my ability to provision, configure, and manage core infrastructure services in a simulated enterprise environment using VMware Workstation/Hyper-V.

## 2. Lab Objectives
- Build a functional Windows Server domain environment from scratch.
- Implement core networking and identity services (AD DS, DNS, DHCP).
- Configure secure file sharing and permissions.
- Deploy basic web services (IIS).

## 3. Environment
- **Hypervisor:** VMware Workstation / Hyper-V
- **OS:** Windows Server (Evaluation), Windows 10/11 (Client)
- **Networking:** Internal isolated lab network

## 4. Architecture
```mermaid
graph TD
    Client[Windows Client] --> DC[Domain Controller]
    DC --> AD[AD DS]
    DC --> DNS[DNS]
    DC --> DHCP[DHCP]
    DC --> FS[File Server]
    FS --> IIS[IIS / Web Server]
```

## 5. Technologies
- Windows Server Administration
- Active Directory Domain Services (AD DS)
- DNS & DHCP
- NTFS and Share Permissions
- IIS (Internet Information Services)
- VMware Workstation / Hyper-V

## 6. Completed Hands-on Areas
- AD DS role installation and Domain Controller promotion
- DNS zone configuration and record management
- DHCP scope configuration
- File Server setup with NTFS and Share permissions
- Manual user creation and management in ADUC
- Basic IIS installation and configuration
- Virtual machine provisioning

## 7. Screenshots / Evidence
Configuration details and screenshots are organized by technology in their respective folders. *(Screenshots to be captured and uploaded from the active lab environment).*

## 8. Troubleshooting
A structured log of issues encountered during lab builds and their resolutions, demonstrating systematic problem-solving skills. See `troubleshooting/README.md`.

## 9. Currently Learning
- PowerShell automation (Currently Learning / Planned)
- Group Policy Object (GPO) management (Currently Learning / Planned)
- Automated user creation via scripts (Currently Learning / Planned)

## 10. Future Automation Roadmap
- Active Directory user provisioning automation
- Infrastructure as Code (IaC) exploration

## 11. Skills Demonstrated
- Systems Administration
- Infrastructure Provisioning
- Identity and Access Management basics
- Technical Documentation
