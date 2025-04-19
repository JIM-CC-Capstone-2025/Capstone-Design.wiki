## Overview
Our project aims to use a controlled honeypot design to investigate various patterns and information about attackers, as well as to validate the efficacy of a telecommunications honeypot infrastructure deployed in AWS. Initially, a baseline environment is established that mimics key components of a real telecom network.

#### Phase 01: Requirements Gathering & Planning
This part of the project involves the planning, research, and outlining that will set us up for our project moving forward. This involves looking into various tools, coming up with a preliminary design of our architecture, and finding the resources needed to host our honeypot.

* Define Objectives
    * Identify key goals (e.g., gathering threat intelligence, analyzing attacker behavior, etc.).
    * List the various components (e.g., web server, VoIP server/SMS gateway?, and logging/analysis tools).
* Identify Tools, Services, & Technologies
    * Determine what various software we might use (e.g., Honeyd for network simulation, Cowrie for SSH honeypot).
    * Decide on additional tools for generating fake data (custom Python/Bash/PowerShell scripts) and for monitoring (AWS CloudWatch?, ELK stack?).

#### Phase 02: Architectural Design
In this phase, we take some of our preliminary research and planning and begin to formulate a better model of what our network will look like.
* Network Layout
    * Planning and designing our AWS network.
    * Creating a high-level network diagram.
* Instance Planning
    * Choosing appropriate instance types and resources.
    * Planning various role separation and honeypot vulnerabilities.

#### Phase 03: AWS Infrastructure Setup
Here is when we set up our AWS infrastructure, taking our previously created netplan, and deploying the various instances and services necessary to host our environment. This part also involves the creation of proper security groups, and configuration of various network components as well as an Amazon Virtual Private Cloud to mimic a more typical network setup. 

* Configure Security Groups
    * Allow inbound traffic on HTTP/HTTPS (ports 80/443) for the web server.
    * Allow inbound traffic on SSH/Telnet (ports 22/23) for SSH and Telnet honeypots.
    * Configure rules for internal services (database, logging, simulated SOC).
    * Open additional ports for simulated services.
* Provision EC2 Instances
    * Launch various EC2 instances for each component (web server, databases, honeypot, etc.)
* Create the VPC and Subnets
    * Set up a VPC with relevant subnets and internet gateway.

#### Phase 04: Deployment of Simulated Telecommunications Components
With our underlying components set up, we were then able to move on to the deployment and configuration of our honeypot components.

* Web Server Deployment
    * Install & configure Apache/Nginx/some other web server.
    * Developing a telecom webpage.
* Other telecommunication components
    * Set up other components to mimic a telecommunications company and create a more believable honeypot.
* Honeypot Software Deployment
    * Installing and configuring Cowrie/Honeyd/other honeypot services on an EC2 instance.
    * Ensure proper functionality of systems.

#### Phase 05: Data Generation and Integration
In this phase, we moved on to generating and creating fake data to integrate within our environment.  

* Configure EC2 instances
    * Create EC2 instances that appear to be external connections
    * Fake data will be generated here
* Data Simulation
    * Develop scripts for generating or manually creating fake data, such as logs, client interactions, financial records, and IP activity. 
    * Scheduling regular tasks/events to simulate regular activity

#### Phase 06: Honeypot Configuration and Hardening.
This section includes the fine-tuning of our environment to not only strengthen our honeypot but also to fine-tune our potential areas of attack. 

* Strengthening the Decoy 
    * Fine-tune service banners, error messages, fake data, and directory structures to appear authentic
    * Adjusting honeypot as necessary.
* Fine Tuning Security Controls
    * Adjusting firewall rules, ACLs, and other permissions

#### Phase 07: Monitoring and Logging
In this phase we will focus on setting up alerts for certain events, as well as set up and configure out log collection software.
* Log Collection
     * Here is where we set up our log collection software, such as Amazon Cloudwatch to collect logs from our systems within our honeypot
* Setting up Alerts 
     * Setting up an AWS alert system like, Amazon SNS, Amazon SQS, or Lambda to send alerts when certain events happen

#### Phase 08: Testing and Tuning
This is where we simulate attacks on our system and determine if things like our alerts and log collections are happening, and if not, adjust accordingly.
* Attack Testing
    * Simulate attacks, either through us or someone else, to test our defenses and verify our system is working
* Adjustments
    * Adjust our system, whether it be something isn't working correctly, or we forgot to fix an exploit

#### Phase 09: Data Analysis 
This is where the bread and butter of our research will happen. We will use what is collected through logs and other software and examine how our system was breached(or attacked) what data was stolen, and how did our system fail.
* Data Analysis
    * Analyze information such as, how the attacker got in, where they targeted, what data was compromised
    * Examine the source of the attack, such as where the attacker came from, what was their purpose, did they use any exploits specific to certain groups
    * Did they leave anything behind, did they take anything, did they encrypt anything, etc

#### Phase 10: Documentation and Reporting
* Maintain Documentation
* Final Report/Reflection