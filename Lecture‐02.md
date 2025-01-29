# Logging 

### _A record of an event._  In this case we are talking about an event on your network and systems.

> Jul 23 05:19:41 ip-106-62-35-61 sshd[10575]: Accepted password for snoopy from 50.138.185.240 port 33899 ssh2
>
> Jul 23 05:19:41 ip-106-62-35-61 sshd[10575]: pam_unix(sshd:session): session opened for user snoopy by (uid=0)
>
> Jul 23 05:20:21 ip-106-62-35-61 sudo: snoopy : TTY=pts/0 ; PWD=/var/log ; USER=root ; COMMAND=/bin/su -
>
> Jul 23 05:20:21 ip-106-62-35-61 su: pam_unix(su-l:session): session opened for user root by snoopy(uid=0)

If done correctly, logging can enable the security principle of **accountability.**  

Who did what and when did they do it?:
* Compliance
* Investigations
* Operations and Maintenance

## Volume Challenge

Logging volume and collection has expanded exponentially. 

Log Management must be considered when implementing any logging effort.

Important to collect only those logs you have a need for as opposed to debug logging for everything (*.* in a syslog sense).

Some logging vendors charge by volume (splunk)

## Log Management

Process for generation, transmission, storage, analysis and disposal

Defined Logging Requirements and Goals:
* Some of these will be based upon regulatory compliance, best practices (NIST SP 800-92)
* Prioritized list of logging sources and data retention requirements.
* * Logging everything and keeping it forever is not a good answer
* CIA of log data.  Original versus modified/normalized
* Organization entity should be in charge of log management


## Logging Infrastructure

Analyze the sizing requirements:
* What is the anticipated **volume** of logs and how will that **grow** in the out years.
* What is the impact of this volume on the network
* Where will the logs be stored and how much **space**?
* Compression?
* Copies?
* Rotation/Destruction/Decay requirements

Staffing and Budget:
* **Who** will analyze these logs, and **what** tools will they have at their disposal?
* Cost, Schedule and Functionality 
* * A 24x7 SOC is expensive

## Log Management Tasks

Are all sources producing logs? Are they making it from source to storage?

Is the rotation scheme working?

Time, is it synchronized?

Do all log sources have an analytic task associated with them?

Log reduction scheme

Log Normalization

## Security Software ([SP 800-93](https://csrc.nist.gov/publications/detail/sp/800-92/final))

![image](https://github.com/user-attachments/assets/46c146ec-9106-4585-817d-abcb8135e9c8)


## Challenges/Approaches

Timestamps and Time Accuracy:
* Use NTP and log in UTC format across the board.
* Validate time sync periodically
* Use an accurate clock

Format and Correlation:
* Logs between data sources are inconsistent.  Is the source ip address in a particular field or is it called something like srcip, attacker ip, srcaddr or ip.
* Normalization is needed to allow a correlated analysis across multiple log sources.

Speed and Indexing:
* SIEM and correlation tools are all well and good but if the data of interest is not ingested or indexed properly then the questions you ask will take a long time to answer

SSD, Spinning Disks, Tape?, Longterm Backup?
* Answer: Tapes! 
* The rest can corrupt or not have enough space

## Syslog vs Agents

Syslog is a standard nearly all devices support

Agents are software running on hosts that provide far more fidelity and functionality than a simple syslog feed.

Agents cannot be deployed to all devices so…

Some combination of syslog and agents are typically part of the logging solution


*** 

In an enterprise network, define buildings by numbers, not names

EX:
* Subnetting based on building number
* 10.9.x.x  (Building Nine)

Time is important for devices on a network

NTP Server:
* Time management on the server
* All servers on the network are synced with NTP

Roaming profiles:
* a computer that isn't in sync with the system, which means it doesn't authenticate the user

If there is a time difference, it makes it a lot harder to investigate 

How long are logs maintained:
* Requires a heck ton of storage
* What kind of logs should be stored?
* Logs can be sent to a lower system and sit there for like a year before deleting them 

Logs can be anything:
* Fail login attempts
* When authentication was lost
* When time is changed
* etc 

Aluma.com:
* a model that can be used for logging 
* can build own knowledge base for logging
* Some may not require internet access 









