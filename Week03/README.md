# Week 3 – Enterprise Server Deployment and Operating System Installation

## Student Information

- **Name:** Paula Ryza F. Babaan
- **Course:** Bachelor of Science in Information Technology (BSIT)
- **Section:** BSIT 4-B
- **Subject:** ITEP 414 – System Administration and Maintenance
- **Week:** 3
- **Project:** Enterprise Server Deployment and Operating System Installation

---

# Project Overview

This project focuses on installing, configuring, and verifying enterprise server operating systems using virtualization. Ubuntu Server LTS was deployed in Oracle VirtualBox following recommended enterprise installation practices. The project also includes a Windows Server Evaluation installation, server verification, BIOS and UEFI comparison, Ubuntu boot process documentation, and professional technical documentation. Through this activity, I gained practical experience in deploying and managing server operating systems within a virtualized environment.

---

# Learning Objectives

After completing this project, I was able to:

- Install Ubuntu Server in Oracle VirtualBox.
- Install Windows Server Evaluation in a virtual machine.
- Configure virtual machine hardware according to enterprise requirements.
- Create administrator and standard user accounts.
- Configure hostname and networking.
- Install and verify OpenSSH Server.
- Verify server functionality using Linux commands.
- Compare BIOS and UEFI firmware.
- Understand the Ubuntu Server boot process.
- Produce professional system administration documentation.

---

# Virtual Machine Specifications

## Ubuntu Server

| Component | Specification |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Ubuntu Server 24.04 LTS |
| VM Name | Ubuntu-Server-Week03 |
| Memory | 4096 MB (4 GB) |
| CPU | 2 Virtual Processors |
| Storage | 40 GB VDI (Dynamically Allocated) |
| Network | NAT |
| Hostname | server01 |
| SSH | OpenSSH Server Installed |

---

## Windows Server Evaluation

| Component | Specification |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server Evaluation |
| VM Name | Windows-Server-Week03 |
| Memory | 4096 MB |
| CPU | 2 Virtual Processors |
| Storage | 40 GB VDI |
| Network | NAT |
| Computer Name | SERVER01 |

---

# Installation Summary

## Ubuntu Server

A new virtual machine was created using Oracle VirtualBox and configured with the required hardware specifications. Ubuntu Server 24.04 LTS ISO was attached and installed using the default English language and keyboard layout. During installation, DHCP networking was accepted, the hostname was configured, a user account was created, and OpenSSH Server was installed. The operating system completed installation successfully and booted into the login terminal without errors.

## Windows Server Evaluation

Windows Server Evaluation was installed in a separate virtual machine using Oracle VirtualBox. The operating system installation completed successfully, an administrator password was created, and the computer name was configured after the first login.

---

# Configuration Summary

## Ubuntu Server

- Ubuntu Server successfully installed
- Hostname configured
- User account created
- DHCP networking enabled
- OpenSSH Server installed
- Internet connectivity verified
- Package repository updated
- System packages upgraded

## Windows Server

- Windows Server successfully installed
- Administrator account configured
- Computer name assigned
- Initial server configuration completed

---

# Verification Results

The following verification tasks were completed successfully.

| Verification | Status |
|-------------|--------|
| Ubuntu Login | ✅ Passed |
| Hostname Verification | ✅ Passed |
| IP Address Verification | ✅ Passed |
| Internet Connectivity (Ping) | ✅ Passed |
| Package Update | ✅ Passed |
| Package Upgrade | ✅ Passed |
| SSH Service Running | ✅ Passed |
| Windows Server Login | ✅ Passed |
| Computer Name Assigned | ✅ Passed |

---

# BIOS vs UEFI Highlights

| BIOS | UEFI |
|------|------|
| Legacy firmware | Modern firmware |
| Supports MBR partitions | Supports GPT partitions |
| Maximum disk size of 2 TB | Supports disks larger than 2 TB |
| Slower boot process | Faster boot process |
| Limited security | Secure Boot supported |
| Keyboard-based interface | Graphical interface with mouse support |

### Why UEFI Replaced BIOS

UEFI has become the standard firmware in modern computer systems because it provides faster startup, improved security through Secure Boot, support for larger storage devices using GPT partitioning, and better compatibility with modern hardware. Compared to BIOS, UEFI offers improved flexibility, enhanced reliability, and a more efficient boot process, making it the preferred firmware for enterprise and personal computing environments.

---

# Ubuntu Boot Process Flowchart

The following diagram illustrates the Ubuntu Server boot sequence from power-on until the login prompt.

<p align="center">
  <img src="diagrams/boot.png" alt="Ubuntu Boot Process Flowchart" width="750">
</p>

### Boot Sequence

1. Power On
2. BIOS/UEFI Initialization
3. Boot Device Detection
4. GRUB Boot Loader
5. Linux Kernel
6. systemd (init)
7. System Services Start
8. Login Prompt

---

# Challenges Encountered

Several challenges were encountered during the installation process. Initially, the virtual machine attempted to boot using iPXE because the Ubuntu Server ISO was not properly attached to the virtual optical drive. This issue was resolved by correctly configuring the storage settings and ensuring the ISO image was selected before starting the virtual machine.

Another challenge occurred when I forgot the username and password created during installation, resulting in unsuccessful login attempts. The issue was resolved by reinstalling the operating system and carefully documenting the credentials before proceeding. I also experienced a VirtualBox memory-related error during the first boot, which was fixed by restarting the virtual machine and verifying the hardware configuration.

These troubleshooting experiences improved my understanding of virtualization, operating system deployment, and the importance of careful documentation during system installation.

---

# Reflection

This laboratory activity provided me with valuable hands-on experience in enterprise server deployment using virtualization technology. Before performing this project, I had only basic knowledge of Linux servers and virtual machines. Through this activity, I learned the complete installation process of Ubuntu Server and Windows Server Evaluation, including creating virtual machines, configuring storage, assigning memory and processors, setting hostnames, creating administrator accounts, and enabling SSH services.

One of the most significant lessons I learned was the importance of planning and documenting every configuration made during installation. I experienced several problems, including boot configuration issues and forgotten login credentials. Instead of becoming obstacles, these problems became learning opportunities that strengthened my troubleshooting skills and improved my confidence in solving technical issues.

I also gained a deeper understanding of the Ubuntu boot process and the differences between BIOS and UEFI firmware. Learning how the firmware initializes hardware, loads the bootloader, starts the Linux kernel, launches system services, and eventually displays the login prompt helped me better understand how operating systems function behind the scenes. Additionally, performing verification commands such as checking the hostname, IP address, internet connectivity, package updates, and SSH service reinforced the importance of validating every server installation before deployment.

Overall, this project enhanced my technical knowledge in virtualization, Linux server administration, Windows Server deployment, and professional documentation. These practical experiences have strengthened my foundation in system administration and prepared me for more advanced server management tasks in future academic projects and professional IT environments.

---

# References

- Ubuntu. (2025). *Ubuntu Server Documentation*. https://ubuntu.com/server/docs
- Ubuntu. (2025). *Ubuntu Server Downloads*. https://ubuntu.com/download/server
- Oracle. (2025). *Oracle VM VirtualBox Documentation*. https://www.virtualbox.org/wiki/Documentation
- Microsoft. (2025). *Windows Server Evaluation Center*. https://www.microsoft.com/evalcenter/
- Microsoft Learn. (2025). https://learn.microsoft.com/
- GNU Project. (2025). *GNU GRUB Documentation*. https://www.gnu.org/software/grub/