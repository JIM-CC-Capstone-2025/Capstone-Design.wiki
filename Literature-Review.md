## Review of Prior Work on Honeypots & State-Sponsored Attacks

Examining the benefit of honeypots and their effectiveness comes mainly from two sources. The 1st source examines the benefits and drawbacks of honeypots while the 2nd one examines the data accuracy and effectiveness of honeypots and the effectiveness of them as a tool to the user. To the best of my knowledge, according to the internet, there hasn’t been a telecommunications infrastructure company built in a honeypot for the purpose we are doing.

Honeypots are a tool used to create fake systems designed to resemble real assets. There are multiple types of honeypots, but in our situation, we are using a research honeypot deployed to examine attackers behaviors, tools and other methods. The main value we will get out of this honeypot will be our threat analysis. The data we collect will allow us to determine(at least in our case) the main target for the attackers, as well as how they got in, and what methods they used, and we will present our findings, like we 
would if this were a real telecommunication company. The main drawbacks for us will be the complexity, resource use and false positives. It will be very complex to create this honeypot, and will take quite a long time and a lot of learning. It will be resource intensive because we need to keep the telecommunication infrastructure up until we gather enough data. False positives will be quite difficult for us because it will skew our data and may affect our research. Honeypots however are a very useful tool to cybersecurity workers as it provides a place to create infrastructure that can be used and isolated. “They are a sophisticated and adaptable tool that, when used judiciously and responsibly, can provide invaluable insights, early threat detection, and enhanced security postures(Canary Trap).”

Honeypots are very useful for data collection, however they can skew data for researchers. According to the siliconAngle, “The discrepancy presents a significant challenge for security researchers and professionals attempting to gauge the real-world impact of vulnerabilities on Confluence servers. If there are 4,000 real servers and more than 240,000 honeypots, is it fair to assess the risk of a vulnerability based on using honeypots when the actual number of possible real targets is much, much lower(siliconAngle)?” Honeypots are very useful for mimicking real life assets, however when it comes to researching the authentic assets, it becomes difficult because it can be hard to differ between authentic and non-authentic assets, especially in our case, if the research is on the effects of attacks on the authentic system, would you include the honeypots because the attacker might have thought it was the authentic system?

In order to improve results from our honeypot, we need to ensure that attackers are unable to detect that they are attacking a honeypot. For this project, we want to focus on detection and research; detecting intrusions and being able to gather data on adversaries’ activities is important to then be able to analyze patterns in the attacker’s methods. Understanding the tactics and strategies of attackers leads to a more informed and strategic approach to improving organization’s defenses (Javadpour et al.). Deciding what type and the complexity of our honeypot is vital to gathering data to analyze; we must consider our options between research, production, high-interaction, and low-interaction honeypots and consider the metrics we are looking to build around (Javadpour et al.). Considering we are trying to be attacked, we will likely look to build a research/high-interaction honeypot to gather as much data as possible and deceive attackers for as long as possible. In order to effectively deceive attackers, we should consider metrics including difference amount deception discrepancy, the difference between a real system and a honeypot; launched attacks, considering the amount of attacks to determine if is good at luring attackers; returned adversaries, the number of adversaries that return multiple times; second sessions, adversaries that use the honeypot for further attacks; wasted time; using ratio, the ratio of adversaries using the honeypot vs accessing them; and traffic volume (Javadpour et al.).

***


## Works Cited

“Analyzing the Value of Honeypots in Cybersecurity.” Canary Trap, Canary Trap, 29 Sept. 2023, www.canarytrap.com/blog/honeypots/. 

Amir Javadpour, Forough Ja'fari, Tarik Taleb, Mohammad Shojafar, Chafika Benzaïd, A comprehensive survey on cyber deception techniques to improve honeypot performance, Computers & Security, Volume 140, 2024, 103792, ISSN 0167-4048, https://doi.org/10.1016/j.cose.2024.103792.

Center for Strategic and International Studies. “Significant Cyber Incidents | Strategic Technologies Program.” CSIS, https://www.csis.org/programs/strategic-technologies-program/significant-cyber-incidents. Accessed 13 February 2025.

Cybersecurity & Infrastructure Security Agency. “Russia State-Sponsored Cyber Threat: Advisories.” Cybersecurity & Infrastructure Security Agency, https://www.cisa.gov/topics/cyber-threats-and-advisories/nation-state-cyber-actors/russia/publications. Accessed 13 February 2025.

Grimminck. “Running a fake power plant on the internet for a month.” Medium, 15 January 2021, https://grimminck.medium.com/running-a-fake-power-plant-on-the-internet-for-a-month-4a624f685aaa. Accessed 13 February 2025.

Nichols, Michelle. “Exclusive: UN experts investigate 58 cyberattacks worth $3 bln by North Korea.” Reuters, 8 February 2024, https://www.reuters.com/technology/cybersecurity/un-experts-investigate-58-cyberattacks-worth-3-bln-by-north-korea-2024-02-08/. Accessed 13 February 2025.

Ribeiro, Anna. “Global alarm intensifies as state-sponsored cyberattacks raise risks to critical infrastructure, national security.” Industrial Cyber, 12 May 2024, https://industrialcyber.co/features/global-alarm-intensifies-as-state-sponsored-cyberattacks-raise-risks-to-critical-infrastructure-national-security/. Accessed 13 February 2025.

Riley, Duncan. “Report finds excessive honeypots are spoiling cybersecurity data accuracy.” Silicone Angle, 02 February 2024, https://siliconangle.com/2024/02/02/report-finds-excessive-honeypots-spoiling-cybersecurity-data-accuracy/. Accessed 13 February 2025.

Wallace, David A. and McCarthy, Amy and Visger, Mark, The Use of Weaponized 'Honeypots' under the Customary International Law of State Responsibility (June 1, 2018). The Cyber Defense Review, Summer 2018, pp. 33 - 42., Available at SSRN: https://ssrn.com/abstract=4237801

Yao, Xu, et al. “Industrial Control Honeypot Based on Power Plant Control System.” Springer Nature Link, 18 February 2022, https://link.springer.com/chapter/10.1007/978-3-030-96140-4_6. Accessed 13 February 2025.

Javadpour, Amir, et al. “A Comprehensive Survey on Cyber Deception Techniques to Improve Honeypot Performance.” Computers & Security, vol. 140, Mar. 2024, p. 103792, https://doi.org/10.1016/j.cose.2024.103792. Accessed 15 Feb. 2025.