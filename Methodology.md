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
    * Planning and designing our AWS network
    * Creating a high-level network diagram
* Instance Planning
    * Choosing appropriate instance types and resources
    * Planning various role separation and honeypot vulnerabilities

#### Phase 03: AWS Infrastructure Setup
* Configure Security Groups
* Provision EC2 Instances
* Create the VPC and Subnets

#### Phase 04: Deployment of Simulated Telecommunications Components
* Web Server Deployment
* Honeypot Software Deployment

#### Phase 05: Data Generation and Integration
* Data Simulation

#### Phase 06: Honeypot Configuration and Hardening
* Strengthening the Decoy 
* Fine Tuning Security Controls

#### Phase 07: Monitoring and Logging
* Log Collection
* Setting up Alerts 

#### Phase 08: Testing and Tuning
* Attack Testing
* Adjustments

#### Phase 9: Data Analysis 
* Data Analysis

#### Phase 10: Documentation and Reporting
* Maintain Documentation
* Final Report/Reflection