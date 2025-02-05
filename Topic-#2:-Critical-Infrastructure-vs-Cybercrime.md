# Problem Statement

Attacks on Telecommunications Companies have been on the rise as things like cell phones become more important to things like 2 Factor Authentication. "The growing use of mobile devices for multifactor authentication increasingly has made telecom providers a juicy target for cybercrime" (Vijayan). With the rise of these attacks, there are significant risks to network security, data integrity, and service availability. These attacks pose threats to individual companies or systems, as well as consumers as these criminals target confidential data.

Cybercriminals target telecommunication networks because of the amount of data telecommunication networks have and transport. One type of data, financial data, is targeted quite a bit due to the confidential data it holds. "What is clear, is that well-structured cybercriminal organizations regard telecommunications providers as incredibly lucrative targets, with one specific area of interest being financial data" (Jackson). Attackers also attack telecommunications companies for large amounts of sensitive data which is then sold on the dark web. Another type of attack, supply-chain attacks are used to disrupt companies and networks. "In supply-chain attacks, hackers compromise third-party vendors or service providers with access to telecommunication networks. By exploiting vulnerabilities in software or hardware that telecommunication industry companies rely on, attackers can gain access to critical systems and steal valuable data or install malicious tools for long-term access" (SOCRadar).

Whether the attacker's intentions are financial, or to cause damage and destruction, with the amount of sensitive data, and the reliance on telecommunications networks, protecting telecommunication companies needs to be a priority.

# Proposed Solution
To combat these challenges, this project will develop a honeypot infrastructure that mimics a real telecommunications company, allowing us to gather intelligence on cyber threats in a controlled environment. The honeypot will be set up on a publicly accessible IP, likely hosted on AWS, and designed to simulate real-world telecommunications infrastructure. It will contain fabricated but realistic external and internal data, including connection records, service logs, financial transactions, and customer information. To enhance authenticity, a fake telecommunications website will also be created.

This project will emphasize collecting intelligence on both financially motivated cybercriminals and actors deploying supply-chain attacks. By analyzing the methods and tactics used by attackers, we can gain valuable insights to improve cybersecurity defenses for real-world telecom networks.

# Scope
* Deploy a honeypot on a publicly accessible IP, likely hosted on AWS.
* Simulate a telecommunications infrastructure, with various components.
* Generate realistic external data such as connection logs, client interactions, and IP activity.
* Create fake internal datasets, including service logs, financial records, and user information.
* Develop a fake telecommunications website to enhance authenticity and attract attackers.
* Monitor and analyze attack patterns, methods, and behavior to improve cybersecurity strategies.

# References
Allan, Katy. “The Growing Concerns in Telecommunication Cybersecurity.” Cyber Magazine, Bizclik Media Ltd, 30 Oct. 2023, [www.cybermagazine.com/articles/the-growing-concerns-in-telecommunication-cybersecurity](www.cybermagazine.com/articles/the-growing-concerns-in-telecommunication-cybersecurity). 

Jai Vijayan, Contributing Writer. Cybercriminals Target Telecom Provider Networks, Dark Reading, 8 Dec. 2023, [www.darkreading.com/threat-intelligence/cybercriminals-target-telecom-provider-networks](www.darkreading.com/threat-intelligence/cybercriminals-target-telecom-provider-networks). 

“Major Cyber Attacks Targeting the Telecommunication Industry (2023 - 2024).” SOCRadar® Cyber Intelligence Inc., SOCRadar®, 13 Dec. 2024, [www.socradar.io/cyber-attacks-telecommunication-industry-2023-2024/](www.socradar.io/cyber-attacks-telecommunication-industry-2023-2024/). 