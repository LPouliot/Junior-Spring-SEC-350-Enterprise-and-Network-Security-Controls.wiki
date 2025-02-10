# Reading

[APT1: Target data breach](https://www.zdnet.com/article/anatomy-of-the-target-data-breach-missed-opportunities-and-lessons-learned/)

# Questions

Who was APT1?
* APT1 is the military unit cover designator of a People's Liberation Army advanced persistent threat that is alleged to be a way of implementing Chinese computer hacking attacks. The group goes under a few names such as Brown Fox, Byzantine Candor, COMMENT PANDA, Comment Crew, Comment Group, G0006, GIF89a, Group 3, PLA Unit 61398, ShadyRAT, and TG-8223. 

https://malpedia.caad.fkie.fraunhofer.de/actor/apt1

How did they typically achieve initial compromise?
* The group achieved initial compromise by making their way into Target's corporate network through third-party vendors. As Target has many vendors, it would only take one to enter the corporate network. For this attack, they entered Target through Fazio Mechanical, a refrigeration contractor. They were able to achieve this by implementing a phishing email to Fazio employees and installing Citadel, a trojan, to be installed on the computers. 

In your own words, what in general is a typical lifecycle of an attack?
* In the steps of a cyber-intrusion for the attack life cycle, there are 7 parts, initial compromise, establish foothold, escalate privileges, internal reconnaissance, move laterally, maintain presence, and complete mission.

Initial compromise:
* Usually individual users or technical vulnerabilities in a public-facing structure are located in the first steps to penetrate a target organization. 

Establish foothold
* Threats will gain access and control one or more computers from the outside via back doors, giving them access to the system through a command shell or GUI.

Escalate privileges
* Administrative access is acquired within the victim's environment, usually obtained through passwords, public key infrastructure certificates, VPNs, or control of system administration computers. 

Internal reconnaissance
* More information is collected on the victim's environment, where the data can be documents, email accounts, and even databases. Usually, this section involves custom scripts and automation to gather data. 

Move laterally
* The attackers will move within a network to other computers that hold more data or important information. They will leverage compromised user credentials or pass-the-hash tools to gain more access to computers or devices.

Maintain presence
* The next step is to ensure continued control over important systems in the network environment from outside the network, installing different types of malware on different computers and using many command and control addresses. The different malware families provide redundancy and make it harder to identify all intruder access points. 

Complete mission
* The goal is to steal data. Once the group finds interest in the compromised systems, they will pack them into files before exfiltrating them, usually through file transfer protocol, file sharing tools, and web upload sites. 

https://ebookcentral-proquest-com.cobalt.champlain.edu/lib/champlain/reader.action?docID=5439836&ppg=76 

What failures of security processes or controls led to Target's compromise in 2013 (Target is the name of the corporation)? 
* Fazio Mechanical, the third party that the cyber attackers utilized to access corporate Target had a very weak anti-malware type. The company used a free version of Malwarebytes anti-malware, which had no real-time protection other than an on-demand scanner. Target should have made all vendors that accessed their systems use appropriate anti-malware software or at least mandate two-factor authentication. The lack of IPS/IDS systems would have sensed unwanted attack traffic, notifying Target staff of the unusual behavior, but the malware tool made by security firm FireEye was in place and sent an alarm but the warning went unnoticed. 

How might this have been mitigated?
* Target should have improved a lot of security measures, such as monitoring and logging activity and implementing POS management tools correctly. Firewall rules and policies should have been implemented, along with reducing the privileges of multiple personnel and contractor accounts. To prevent potential threats, Target should also implement training for all workers on password rotations, which makes a secure password, and how to apply two-factor authentication. Target also should have limited or disabled vendor access to their network, as third-party vendors are easy getaways for attackers to enter corporate networks. 


