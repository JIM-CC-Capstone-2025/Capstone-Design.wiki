# Overview

# Phase 03/04: Infrastructure Setup

### Webpage 

This week, we finished coding our second draft of our webpage. This was pushed to our NGINX server. 

![image](https://github.com/user-attachments/assets/49be1ad9-8d17-422c-b1a5-236269a79f18)


### soc-jim

* Moved from ELK stack to Wazuh as I was having issues and, with the semester coming to the end, ran out of time; may revisit when we move from vCenter to AWS

* Attempted to install Wazuh's newest version but ran into issues with our VM not having enough storage

* Used older version, installed ,and got wazuh running

* Created and installed new agent in dashboard to web01

* Couldn't verify if agent worked, as our web browser on our vm kept crashing, and according to vcenter our storage usage exceeds what our vm has for storage

* We deployed a new VM on Rocky OS so that we would be able to move forward, this time moving to Wazuh for our monitoring components. This was added to our inventory spreadsheet.


### Telecommunication Services research

We also did research into various telecommunication services so that we can begin to expand on our infrastructure to create something that might attract attackers.

#### Voice over IP (VoIP) Services

Overview: VoIP enables voice communication over the internet, a staple service for modern telecom companies. There are two ways we could approach this, actually incorporating VoIP services or mimicking a VoIP service, which, from my understanding, could be more complicated to mimic than the actual deployment. 

Requirements:

* A VoIP server application (e.g., Asterisk or FreeSWITCH).​
* SIP (Session Initiation Protocol) support.​
* Network infrastructure capable of handling VoIP traffic.​

Implementation Steps:

* Install the VoIP server software on a dedicated VM.​
* Configure SIP trunks and endpoints to simulate internal and external communications.​
* Set up call routing rules and voicemail services.​
* Monitor and log all call attempts and interactions for analysis.

#### Web Hosting and Customer Portal
Overview: Telecom companies often provide customers with web portals for account management, billing, and support.​ This would likely include additions made within our webserver, implementing PHP, and attaching a database. 

Requirements:

* Web server software (in our case Nginx).​
* A database system (e.g., MySQL or PostgreSQL) for storing user data.​
* SSL/TLS certificates for secure communication.​

Implementation Steps:

* Set up the web server on a VM and install necessary software.​
* Develop a mock customer portal with login functionality and dashboard features.​
* Populate the database with simulated customer data.​
* Implement SSL/TLS to secure the portal.​
* Log all access attempts and user interactions for monitoring purposes.​

#### Billing and Account Management Systems

Overview: Billing platforms allow customers to view invoices, make payments, and manage their accounts.​ This will likely be emulated in some fashion, whether we decide to implement these systems or not. 

Requirements:

* Billing software (e.g., a customized application or open-source solutions).​
* Integration with the customer portal.​
* Secure handling of payment information.​

Implementation Steps:

* Develop or deploy billing software on a VM.​
* Integrate with the existing customer portal for seamless access.​
* Populate with simulated billing data and payment records.​
* Ensure compliance with security standards for handling payment information.