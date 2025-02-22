# Week 4 - TTPs

## Read the following:

The following [report](https://www.cybereason.com/blog/threat-analysis-from-icedid-to-domain-compromise) was co-authored by a CNCS graduate.  We will be using the ATT&CK group discussed in the report as an applied case study with hopes of detecting similar TTP's (Tactics, Techniques, and Procedures) in our miniature enterprise with Wazuh.  Be prepared to discuss some of the novel techniques employed by the attacker.

## Deliverable.  

Pick 1 Tactic, Technique or Procedure that is of interest to you and describe in your own words how the attacker's TTP could be identified by a defender.

***

In the Persistence (scheduled task) activity that took place within the timeline of the attack, they borrowed a technique from Conti. The application AteraAgent RMM tool was installed on several machines. The report explains that Atera is a real tool used for remote administration. RMM means remote monitoring and management, while the specific tool that was used was AteraAgent. This remote monitoring and management software allows admin users to monitor system activity in real-time. It can also be used to scale up, most likely with permissions, and manage any devices that are connected to the tool. This monitoring system provides options such as:
* System resources
* Logged-in users
* Network & IP Monitoring
* SNMP Monitoring
* Windows updates
* SQL Server
* Exchange
* Active Directory
* Hyper-V & SNMP enabled devices

The ability to implement IT automation profiles and assign them to different devices or end-users amplifies the power of the remote managing tool. 
Once understanding the tool, the defender can learn from the TTP the attacker uses. From the report, the attacker installed the AteraAgenet RMM tool on several machines, utilizing it to create a "backdoor" for themselves in case their initial installations and mechanisms were discovered. Due to the tool being professionally used, it's less likely to be detected by antivirus or EDR, or written as a false positive. The installation of the AteraAgent is alteraagent.exe, which is an executable file. The executable file can act like a Trojan, looking harmless at first, but then acting maliciously once it's installed. The best way to look for any backdoor installations, especially for AterAgent.exe, is to look in the subfolder of "C:\Program Files". The program has no visible window as it is not a Windows core file, so it must be uninstalled in the Control Panel. Although it does not exactly say this in the report, the attacker could have disguised Malware as AteraAgent.exe, which then could have placed it in C:\Windows or C:\Windows\System32 instead. 


Resources:

[Atera Agent - all questions answered](https://www.atera.com/blog/agent-faq/#:~:text=Why%20is%20Atera%20agent%20on,%2C%20memory%2C%20and%20disk%20usage.)

[Remote monitoring and management software](https://www.atera.com/features/remote-monitoring-and-management/)

[What is AteraAgent.exe?](https://www.file.net/process/ateraagent.exe.html)


