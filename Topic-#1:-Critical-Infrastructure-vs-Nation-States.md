# Problem Statement

Cyber threats have been on a significant increase in recent years, with cyberattacks targeting telecommunications infrastructure becoming more frequent and sophisticated (Bradley). With the rise of these attacks, there are significant risks to network security, data integrity, and service availability. These attacks don’t just pose threats to individual companies or systems, but they also bring concerns to national security as well. A report from the Centre for Cybersecurity highlights that telecommunications companies are prime targets for cyber threats, given their critical role in national infrastructure and global connectivity (Center for Cybersecurity).

State-sponsored and terrorist cyberattacks often target telecommunication systems for a variety of reasons. Terrorist hackers looking to extort these companies may target them because they provide services that handle sensitive information and depend on high uptime. This means these companies are more likely to pay a ransom in the event of a ransomware attack. State-sponsored attacks, on the other hand, might target telecommunications companies for their strategic value in national infrastructure. These companies facilitate communication for governments, military operations, and critical industries, making them prime targets for cyber espionage, intelligence gathering, and even disruption of essential services (Kapko). Recent reports indicate that China-linked cyber actors have infiltrated major telecom networks to conduct long-term surveillance and intelligence operations (Lyons).

Traditional security measures focus primarily on prevention and detection, which often leads to a lack of real-time intelligence on evolving threats. To effectively mitigate cyber threats, organizations need proactive security measures that allow them to gather intelligence, analyze attack patterns, and develop improved defense mechanisms.

# Proposed Solution
To address these challenges, this project will develop a honeypot infrastructure designed to mimic a real telecommunications company, allowing us to collect intelligence on cyber threats in a controlled environment. The honeypot will be set up on a publicly accessible IP, likely hosted on AWS, and will include fake external and internal data such as connection records, service logs, financial data, and client information. A fake telecom website will also be created to add authenticity.

This project will focus on tracking nation-state tactics. Additionally, we will implement analysis tools to study how attackers attempt to establish persistence, move laterally, and exfiltrate data.

# Scope
* Deploy a honeypot on a publicly accessible IP, likely hosted on AWS.
* Simulate a telecommunications infrastructure, with various components.
* Generate realistic external data such as connection logs, client interactions, and IP activity.
* Create fake internal datasets, including service logs, financial records, and user information.
* Develop a fake telecommunications website to enhance authenticity and attract attackers.
* Monitor and analyze attack patterns, methods, and behavior to improve cybersecurity strategies.

# References

Bradley, Tony. “Improving Cybersecurity With AWS's Threat Intelligence Honeypot System.” Forbes, 3 October 2023, 
https://www.forbes.com/sites/tonybradley/2023/10/03/improving-cybersecurity-with-awss-threat-intelligence-honeypot-system/. Accessed 1 February 2025.

Center for Cybersecurity. “The cyber threat against the telecom sector.” Centre for Cybersecurity, June 2022, 
https://www.cfcs.dk/globalassets/cfcs/dokumenter/trusselsvurderinger/en/archived/cfcs-the-cyber-threat-against-the-telecom-sector.pdf. Accessed 1 
February 2025.

Deloitte. “Global Cyber Executive Briefing.” Deloitte, https://www.deloitte.com/za/en/services/risk-advisory/research/Telecommunications.html. Accessed 
1 February 2025.

Kapko, Matt. “Feds raise alarm on China-linked infiltration of telecom networks.” Cybersecurity Dive, 4 December 2024, 
https://www.cybersecuritydive.com/news/china-linked-attacks-infiltrate-networks/734576/. Accessed 1 February 2025.

Lyons, Jessica. “China's Volt Typhoon breached Singtel, reports say.” The Register, 6 November 2024, 
https://www.theregister.com/2024/11/06/chinas_volt_typhoon_breached_singtel/. Accessed 1 February 2025.