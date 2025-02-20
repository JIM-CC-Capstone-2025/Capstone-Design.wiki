## Overview
Our project aims to use a controlled honeypot design to investigate various patterns and information about attackers, as well as to validate the efficacy of a telecommunications honeypot infrastructure deployed in AWS. Initially, a baseline environment is established that mimics key components of a real telecom network.

#### Requirements Gathering & Planning
This part of the project involves the planning, research, and outlining that will set us up for our project moving forward. This involves looking into various tools, coming up with a preliminary design of our architecture, and finding the resources needed to host our honeypot.

* Define Objectives
    * Identify key goals (e.g., gathering threat intelligence, analyzing attacker behavior, etc.).
    * List the various components (e.g., web server, VoIP server/SMS gateway?, and logging/analysis tools).
* Identify Tools, Services, & Technologies
    * Determine what various software we might use (e.g., Honeyd for network simulation, Cowrie for SSH honeypot).
    * Decide on additional tools for generating fake data (custom Python/Bash/PowerShell scripts) and for monitoring (AWS CloudWatch?, ELK stack?).

#### Architectural Design
* Network Layout
* Instance Planning
#### AWS Infrastructure Setup
* Configure Security Groups
* Provision EC2 Instances
* Create the VPC and Subnets
#### Deployment of Simulated Telecommunications Components
* Web Server Deployment
* Honeypot Software Deployment
#### Data Generation and Integration
* Data Simulation
#### Honeypot Configuration and Hardening
* Strengthening the Decoy 
* Fine Tuning Security Controls
#### Monitoring and Logging
* Log Collection
* Setting up Alerts 
#### Testing and Tuning
* Attack Testing
* Adjustments
#### Data Analysis 
* Data Analysis
#### Documentation and Reporting
* Maintain Documentation
* Final Report/Reflection