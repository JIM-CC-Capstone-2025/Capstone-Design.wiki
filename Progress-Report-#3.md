# Overview

# Phase 03/04: Infrastructure Setup

### Webpage 

This week, we finished coding our second draft of our webpage. 

![image](https://github.com/user-attachments/assets/49be1ad9-8d17-422c-b1a5-236269a79f18)


### soc-jim

* Moved from ELK stack to Wazuh as I was having issues and, with the semester coming to the end, ran out of time; may revisit when we move from vCenter to AWS

* Attempted to install Wazuh's newest version but ran into issues with our VM not having enough storage

* Used older version, installed ,and got wazuh running

* Created and installed new agent in dashboard to web01

* Couldn't verify if agent worked, as our web browser on our vm kept crashing, and according to vcenter our storage usage exceeds what our vm has for storage

* We deployed a new VM on Rocky OS so that we would be able to move forward, this time moving to Wazuh for our monitoring components.


### 