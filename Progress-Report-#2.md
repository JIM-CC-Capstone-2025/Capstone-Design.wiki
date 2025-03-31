# Overview
This week, we mainly worked on getting some of our initial infrastructure set up within vCenter. This involved the development of Google sheets for tracking our IPs as well as our usernames and passwords, and configuring networking on our various VMs and our firewall. We also began preliminary work on our ELK stack and our web server.

# Phase 03/04: Infrastructure Setup

Instead of using AWS for our testing phase, we have decided to use the cyber.local vCenter instance. This removes the requirement of setting up security groups and provisioning EC2 instances for now. Instead, we have created the following VMs in vCenter:

 - Firewall (Vyos)
 - Database
 - SOC
 - Jumpbox
 - Webserver

These are all have the following network configurations:  
| VM Name  | Network       | IP Address                                                     | Services Hosted | GitHub Configuration link |
|----------|---------------|----------------------------------------------------------------|-----------------|---------------------------|
| fw-jim   | WAN, DMZ, LAN | WAN: 10.0.17.200/24<br>LAN: 192.168.1.1/24<br>DMZ: 192.168.2.1/24 |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/fw-jim) |
| db-jim   | LAN           | 192.168.1.2                                                    | MySQL           |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/db-jim) |
| soc-jim  | LAN           | 192.168.1.3                                                    |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/soc-jim) |
| jump-jim | LAN           | 192.168.1.4                                                    |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/jump01-jim) |
| web-jim  | DMZ           | 192.168.2.100                                                  | NGINX           |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/web-jim) |

## Users

All VMS have had the default password changed, and each group member has an administrative user with an individual password. All of this information has been documented within a Google Sheet as well. 

## ELK Stack

**Intro into ELK Stack**

- Installed Docker and Docker Compose to use containers to set up ELK Stack
- Currently have Elasticsearch installed
- Created containers for Elasticsearch, however, Elasticsearch will not run
- Currently searching for answers for fixing, "Elasticsearch died while starting up, with exit code 78"
- Only option currently exploring is something to do with lack of memory on vm for Elasticsearch to use

## JIM Telecommunications Design

We have also begun work on designing and developing our webpage. A preliminary placeholder webpage with several different pages was compiled and hosted on our web server via NGINX. Additionally, a draft of what an end product was created via graphic editing tools. These drafts will then be recreated using HTML, CSS, and Javascript once the design has been finalized.

### Placeholder Homepage

![image](https://github.com/user-attachments/assets/747e21f5-1c11-467a-a3c8-99fd7b816c8a)

### Homepage - Draft 01

![image (4)](https://github.com/user-attachments/assets/9e6cc69a-1a7e-4fed-b4ff-af61227364cd)

