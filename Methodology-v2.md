# Overview
Our project aims to use a controlled honeypot design to investigate various patterns and information about attackers, as well as to validate the efficacy of a telecommunications honeypot infrastructure deployed in AWS. Initially, a baseline environment is established that mimics key components of a real telecom network.

## Phase 01: Requirements Gathering & Planning
This part of the project involves the planning, research, and outlining that will set us up for our project moving forward. This involves looking into various tools, coming up with a preliminary design of our architecture, and finding the resources needed to host our honeypot.

* Define Objectives
    * Identify key goals (e.g., gathering threat intelligence, analyzing attacker behavior, etc.).
    * List the various components (e.g., web server, database server, and logging/analysis tools).
* Identify Tools, Services, & Technologies
    * Determine what various software we might use (e.g., Honeyd for network simulation, Cowrie for SSH honeypot, nginx for webserver).
    * Prepare additional tools for generating fake user data (custom Python scripts) and for monitoring (ELK stack).

## Phase 02: Architectural Design
In this phase, we take some of our preliminary research and planning and begin to formulate a better model of what our network will look like.
* Network Layout
    * Planning and designing our AWS network.
    * Creating a high-level network diagram.
* Instance Planning
    * Choosing appropriate instance types and resources.
    * Planning various role separation and honeypot vulnerabilities.

### Network Layout

![image](https://github.com/user-attachments/assets/bc65ebb6-d90f-4f9b-814f-bddf2179ab78)

## Phase 03: AWS Infrastructure Setup
Here is when we set up our AWS infrastructure, taking our previously created netplan, and deploying the various instances and services necessary to host our environment. This part also involves the creation of proper security groups, and configuration of various network components as well as an Amazon Virtual Private Cloud to mimic a more typical network setup.

**We will not yet allow external traffic on the network during this phase.**

* Configure Security Groups
    * Allow inbound traffic on HTTP/HTTPS (ports 80/443) for the web server.
    * Allow inbound traffic on SSH/Telnet (ports 22/23) for SSH and Telnet honeypots.
    * Configure rules for internal services (database, logging, simulated SOC).
    * Open additional ports for simulated services.
* Provision EC2 Instances
    * Launch various EC2 instances for each component (web server, databases, honeypot, etc.)
* Create the VPC and Subnets
    * Set up a VPC with relevant subnets and internet gateway.

### VMs & Network Info

These are all have the following network configurations:  
| VM Name  | Network       | IP Address                                                     | Services Hosted | GitHub Configuration link |
|----------|---------------|----------------------------------------------------------------|-----------------|---------------------------|
| fw-jim   | WAN, DMZ, LAN | WAN: 10.0.17.200/24<br>LAN: 192.168.1.1/24<br>DMZ: 192.168.2.1/24 |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/fw-jim) |
| db-jim   | LAN           | 192.168.1.2                                                    | MySQL           |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/db-jim) |
| soc-jim  | LAN           | 192.168.1.3                                                    |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/soc-jim) |
| jump-jim | LAN           | 192.168.1.4                                                    |                 |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/jump01-jim) |
| web-jim  | DMZ           | 192.168.2.100                                                  | NGINX           |                         [1](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/tree/main/web-jim) |

All VMS have had the default password changed, and each group member has an administrative user with an individual password. All of this information has been documented within a Google Sheet as well. 

## Phase 04: Deployment of Simulated Telecommunications Components
With our underlying components set up, we were then able to move on to the deployment and configuration of our honeypot components.
* Web Server Deployment
    * Install & configure Nginx.
    * Install our telecom webpage.
* Database Server Deployment
    * Install and configure databases and access accounts.
* ELK Stack Deployment
    * Set up ELK stack and finalize logging goals.
    * Potential Docker Compose Install
    * Set Up Elasticsearch and Kibana
    * Potential use of Logstash, potentially skipping if favor of using beats to get logs
* Other telecommunication components
    * Set up other components to mimic a telecommunications company and create a more believable honeypot.

### Web Server Deployment
The Nginx configuration can be found [here] and the telecom webpage files can be found [here.]

### Database Server Deployment
The mysqld scripts can be found [here.]

Our database setup is as follows:
(make image later)

## Phase 05: Data Generation and Logging
* Run data generation scripts for our database(s).
* Set up logging
    * Logs for Nginx, ssh logs, system logs, etc. for applicable systems.
    * Test logging to ensure it works.
    * logging will be done through the use of elastic agents
    * these will be created through the kibana interface
    * we then deploy them on our other computers to send data to our elasticsearch instance which can be viewed in kibana
    * we will be able to filter and search for logs using logstash

## Phase 06: Monitoring and Logging
In this phase, we will focus on setting up alerts for certain events and testing our systems.
* Setting up Alerts 
     * Setting alerts for important events based on collected logs
     * Alerts will be created through kibana using data stored in elasticsearch
     * we can create certain thresholds where alerts will be triggered and we can have them send alerts through platforms like slack
     * this includes things like cpu usage, disk usage etc
     * ELK stacks can also be used to detect weird patterns through data in real-time or historical data
* Backing Up Logs
     * Set up a backup/export schedule for our log data.
* Testing/Verifying Logging
    * Confirm that every attack step is captured in our logging system (e.g., Wazuh should show spikes, alerts, or logs corresponding to each test).
    * Ensure that events are timestamped properly and show appropriate metadata (e.g., source IPs, request types, command histories).
    * Some logs to verify:
        * NGINX access and error logs show the HTTP attack patterns.
        * SSH/Telnet logs capture connection attempts and command histories.
        * File changes or privilege escalations on VMs are picked up by auditd, osquery, or file integrity monitoring systems.
* Check Alert Triggers:
    * Verify alerts are firing when expected, such as when:
        * 10 failed login attempts occur within 1 minute.
        * Unusual ports are accessed.
        * Webshell behavior or reverse shell activity is detected.
    * Adjust thresholds and alerting logic if alerts are too noisy or not sensitive enough.



## Phase 07: Allowing External Connections
In this phase, we will allow external connections into our network and collect data.
* Allow network connections to our DMZ.
    * Adjust Firewall and security group rules to allow for various connections from IP addresses all over the internet, essentially opening the floodgates for potential attackers.
        * Within AWS, navigate to "EC2", and then to "Security groups". Here, we will adjust our various security groups for our instances within AWS, creating rules to allow for SSH, HTTP/HTTPS, and any other potential protocols we might need to be accessed from outside IP addresses.
        * Adjusting our fw-jim rules, allowing outside connections to see more of our critical infrastructure, essentially priming our honeypot with honey. 
* After deploying our infrastructure, we will need to wait for attacks/events to occur. In order to promote this, there are several things we can do:
    * Try to get our JIM telecom webpage out to larger communities to try to bait more attackers.
    * Open our webpage to various Champlain cyber communities to try to get individuals to try to interact and attack our page. Additionally we could resort to other online communities, such as Reddit, Discord, or other cybersecurity communities, to produce a similar effect.
        * We put together an [example post](https://github.com/JIM-CC-Capstone-2025/Capstone-Design/blob/main/Other-Resources/Community-Post.md) so that we can quickly get our project out there.
    * If we still are not receiving the data we would like, we can do our own research into hacking our own environment, and do our own testing. 

## Phase 08: Testing and Tuning
If no attacks occur within a reasonable amount of time, we will simulate attacks on our own network. If attacks do occur frequently, we might have to patch vulnerabilities to see how attackers might try to get back in.
* ### Attack Testing:
    * Use tools like Metasploit, nmap, and Nikto from either an external machine or a test AWS instance to simulate reconnaissance, scanning, exploitation, and post-exploitation behavior.
        * For example, run nmap -sV -p- 192.168.2.100 to simulate an external attacker scanning the DMZ web server.
        * Use Metasploit to attempt brute-force attacks on SSH/Telnet services or known CVEs relevant to the services we are mimicking.
    * Attempt common exploits on known services (e.g., SQL injection on the web login page, directory traversal via HTTP).
    * Conduct lateral movement simulations by pivoting from the DMZ to the internal LAN, attempting to breach db-jim or soc-jim.

* ### Adjustments:
    * Fix Missing or Broken Logging:
        * If log files aren’t populating or aren’t being sent to the SOC server, investigate issues like:
             * Filebeat misconfiguration (filebeat.yml inputs, Elasticsearch output paths if we take this path).
             * Log file permission issues.
             * Incorrect timezone/date settings causing logs to appear “out of sync.”
        * Update configurations and redeploy agents if necessary.
    * Edit ELK Stack Alerts
        * Add or modify new or existing alerts based on the IOC we are targeting
        * Edit these alerts to target the data we need, or are missing in the original deployment
    * Patch or Modify Vulnerabilities
        * If attackers exploit a vulnerability too easily, patch it to see if they change their approach:
            * Example: Update an old vulnerable version of MySQL and observe if attackers attempt privilege escalation via other methods.
        * Alternatively, introduce new vulnerabilities to diversify attack vectors and study behavior changes.
            * Example: Add an outdated PHPMyAdmin install or leave a misconfigured cronjob vulnerable to injection.
    * Adjust Firewall or Security Groups
        * Depending on our findings, we might need to adjust our EC2 security groups as well as our firewall configuration in order to open/close certain vulnerabilities as we see necessary.   
    * Tune Fake Data and Environment Believability
        * Review how “real” our environment feels from an attacker’s perspective.
        * Some things to consider:
            * Is the fake telecom website detailed and interactive enough?
            * Do the database tables have believable fake user records, billing data, etc.?
            * Update front-end content, back-end schemas, and login behaviors to improve realism.
            * What has our overall feedback looked like?
    * Improve System Performance
        * If we face issues of performance, we might need to adjust our EC2 instance specifications within AWS to better support our environment.

## Phase 09: Data Analysis 
This is where the bread and butter of our research will happen. We will use what is collected through logs and other software and examine how our system was breached(or attacked) what data was stolen, and how did our system fail.
* Data Analysis
    * Analyze information such as, how the attacker got in, where they targeted, what data was compromised
    * Examine the source of the attack, such as where the attacker came from, what was their purpose, did they use any exploits specific to certain groups
    * Did they leave anything behind, did they take anything, did they encrypt anything, etc

## Phase 10: Documentation and Reporting
* Maintain Documentation
  * Document any service setup
  * Document findings
* Final Report/Reflection
  * Report on our findings such as who attacked our systems
  * What did they target
  * What security measure or system failed
  * What we missed in terms of security
  * What alerts worked and what ones did we miss
  * what exploit(if any) was used
  * what information was targeted/stolen