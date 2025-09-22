# Cyber-Security-Task-1
# 🛡️ Network Reconnaissance Internship Report

![License](https://img.shields.io/badge/License-Educational-blue)
![Nmap](https://img.shields.io/badge/Tool-Nmap-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vedant Narayanrao Nagpure  
**Date:** 22-Sep-2025  

---

## Table of Contents
- [Overview](#overview)  
- [Devices Scanned](#devices-scanned)  
- [Open Ports and Services](#open-ports-and-services)  
- [Recommendations](#recommendations)  
- [Report Files](#report-files)  
- [Tools Used](#tools-used)  
- [License](#license)  

---

## Overview
This repository contains the internship report for a **network reconnaissance task**. The goal was to scan and analyze open ports and services on multiple network devices, identify potential security risks, and provide recommendations for securing the network.

---

## Devices Scanned
| Device   | IP Address   | MAC Address       | OS                        | Notes                 |
|----------|--------------|-----------------|---------------------------|----------------------|
| Router   | 10.0.11.206  | DC:2C:6E:19:8B:94 | MikroTik RouterOS 6.49.17 | Main network router |
| PC       | 10.0.11.1    | [Fill MAC]        | [Fill OS]                 | Personal workstation |
| Device 3 | 10.0.11.12   | [Fill MAC]        | [Fill OS]                 | Another network device |

---

## Open Ports and Services
The scanned devices were found to have multiple open ports and services.  

**Critical findings include:**
- **FTP (port 21)** – High risk: unencrypted credentials  
- **Telnet (port 23)** – High risk: unencrypted login  
- **HTTP (port 80)** – High risk: vulnerable web interface  
- **SSH, WinBox, Bandwidth-test** – Medium to High risk depending on configuration  

---

## Recommendations
- Disable unused or insecure services.  
- Restrict management interfaces to trusted internal hosts.  
- Update devices to the latest firmware or OS version.  
- Use secure alternatives (SSH, HTTPS, SFTP) instead of unencrypted services.  


---

## Tools Used
- **Nmap 7.98** – for network scanning and service detection  

---

## License
This repository is for **educational and internship purposes only**.
