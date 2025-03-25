This week we mainly worked on getting some of our initial infrastructure set up within vCenter. This involved the development of Google sheets for tracking our IPs as well as our usernames and passwords, and configuring networking on our various VMs and our firewall. we also begun preliminary work on our ELK stack and our web server.

# Phase 03: (AWS?) Infrastructure Setup

Instead of using AWS for our testing phase, we have decided to use the cyber.local vcenter instance. This removes the requirement of setting up security groups and provisioning EC2 instances for now. Instead, we have created the following VMs in vcenter:

 - Firewall (Vyos)
 - Database
 - SOC
 - Jumpbox
 - Webserver

These are all have the following network configurations:  
![{BE8D0DC9-1050-4576-91BD-6213D7A6D306}](https://github.com/user-attachments/assets/059e23dd-e023-4694-8f42-bae461d1bf9f)

# Users

All vms have the default password changed, and each of the group members have their own administrative user, with their own individual password. 

# ELK Stack

**Intro into ELK Stack**

- Installed Docker and Docker Compose to use containers to set up ELK Stack
- Currently have Elasticsearch installed
- Created containers for Elasticsearch, however Elasticsearch will not run
- Currently searching for answers for fixing, "Elasticsearch died while starting up, with exit code 78"
- Only option currently exploring is something to do with lack of memory on vm for Elasticsearch to use

# Phase 04: Deployment of Simulated Telecommunications Components
