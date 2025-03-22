# Phase 03: (AWS?) Infrastructure Setup

Instead of using AWS for our testing phase, we have decided to use the cyber.local vcenter instance. This removes the requirement of setting up security groups and provisioning EC2 instances for now. Instead, we have created the following VMs in vcenter:

 - Firewall (Vyos)
 - Database
 - SOC
 - Jumpbox
 - Webserver

These are all have the following network configurations:  
![{BE8D0DC9-1050-4576-91BD-6213D7A6D306}](https://github.com/user-attachments/assets/059e23dd-e023-4694-8f42-bae461d1bf9f)

# Phase 04: Deployment of Simulated Telecommunications Components
