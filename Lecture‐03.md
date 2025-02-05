# Network Segmentation

## The Flat network

Easy to maintain (CYBER Network is an example):
* All hosts and services can talk to one another
* Workstation to Workstation
* Server to Server
* SSH and RDP anywhere 

Difficult to monitor and secure:
* Attacks can easily traverse network
* Attacks aren’t visible if they don’t traverse a network appliance (router, firewall, IDS)
* Rate and speed of infection and compromise is high

## Isolate Management from LAN/Production

How can we separate traffic and services like ...
* SSH, SysLog, RDP so that it always originates from an isolated and protected space?

!  = Traffic that violates this policy becomes very visible & becomes an exception, rather than noise in non-segmented network


## Introduction to Network Security

Network security is essential for protecting sensitive data from unauthorized access, theft, or damage. 

It mitigates cyber threats like malware, ransomware, and data breaches, ensuring that networks remain available and reliable for both users and applications. 

The integrity and confidentiality of data are paramount in a digital world where cyberattacks are increasingly sophisticated.


## Segmentation

Segmentation involves dividing a network into smaller, isolated zones to improve security and operational efficiency.

By segmenting networks based on function, security level, or department, organizations can limit the lateral movement of attackers within their networks. 

This approach not only enhances security but also simplifies compliance with regulatory standards.

![image](https://github.com/user-attachments/assets/2a701af6-7f53-4971-aca9-036b25a6bf82)

## Advanced Log Management

This refers to the centralized collection, analysis, and storage of logs from various network devices and applications. 

Tools like Wazuh provide advanced log management capabilities, enabling organizations to detect threats early and comply with legal and regulatory requirements. 

By analyzing logs, security teams can identify suspicious activities and take proactive measures to protect their networks.

## Overview - Network Segmentation

Network segmentation isolates traffic flows within a network using firewalls, virtual LANs (VLANs), and other tools to enhance security and network performance.

Objectives:
* Enhance security by limiting the scope and impact of potential attacks.
* Improve network performance by reducing unnecessary traffic.
* Meet specific compliance requirements by ensuring that data is handled securely and appropriately.

Benefits:
* Stronger security posture through reduced attack surfaces.
* Enhanced network performance and efficiency.
* Simplified troubleshooting and incident response processes.

## Implementing Segmentation

1. Identify and classify network assets based on their security needs.
1. Design a segmentation architecture that aligns with organizational requirements.
1. Implement controls like firewalls, VLANs, and access control lists (ACLs) to enforce the segmentation effectively.

Example:
> Isolating management networks to restrict access to authorized personnel only, thereby protecting critical infrastructure components from unauthorized access.

## Wazuh for Log Management

An open-source Security Information and Event Management (SIEM) tool that provides comprehensive log collection, analysis, and storage capabilities. It exceeds traditional syslog servers by offering advanced threat detection, anomaly detection, and SIEM functionalities.

## Deploying Wazuh

1. Install the Wazuh manager on a central server and deploy agents on systems to be monitored.
1. Configure agents to forward logs to the manager for analysis.
1. Define rules and filters to identify potential threats and security incidents.

Example:
> Deploying Wazuh agents across servers and workstations enables centralized log monitoring and analysis, enhancing the organization's ability to detect and respond to threats.


## Benefits of Modern Log Management

_Detection:_ By analyzing logs, Wazuh can identify suspicious activities and potential security threats.

_Analysis:_ Provides detailed insights into security events, aiding in root cause analysis.

_Response:_ Offers actionable data to facilitate faster and more effective incident responses.

Real-world Application:
> Detecting malware infections by monitoring logs for signs of unauthorized access or abnormal file modifications.

## Week 3

* The LAN
* the MGMT Segment
* Log 01 is retired
* wazuh and mgmt02
* A New Firewall
* * fw-mgmt
* * RIP routing
* wks1
* * win10
* mgmt02
* * server 2019
* Set up Wazuh (Lab 3.2)
* https://wazuh.com/platform/overview/

Labs 3.1 and 3.2 focus on network segmentation and modern log management using Wazuh. 

Segmentation involves dividing a network into smaller parts to enhance security and manageability. 

By implementing a new firewall and MGMT network in Lab 3.1, it isolates management traffic from the main LAN, improving security. 

Lab 3.2 introduces Wazuh, an advanced SIEM system, for refined log analysis and intrusion detection, replacing traditional syslog servers. 

Together, these labs illustrate the importance of structured network security strategies, including effective segmentation and advanced log monitoring.

![image](https://github.com/user-attachments/assets/2b0947a4-6028-4e0f-9ac4-5efad97959c1)












