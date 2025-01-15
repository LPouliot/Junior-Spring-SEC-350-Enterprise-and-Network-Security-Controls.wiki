# Lab 1.1 - Routing and DMZ

## Pre-Lab: Start Tech Journal

Many of the commands and configurations used in this lab will be repeated throughout the course. Therefore, creating a well organized and thorough Tech Journal is critical to success.  Deliverables 9 and 10 of the lab require submission of your Tech Journal.  Instead of completing at the end, it is ideal to collect your notes as you go through the lab.

## Student IP assignments

[IP Assignment Spreadsheet](https://docs.google.com/spreadsheets/d/1QfUMFhFyiDqfvJU24Fav5s71LYY_LKGA/edit?usp=sharing&ouid=103625342804503359069&rtpof=true&sd=true)

[Default Passwords](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit?usp=sharing)

### IP Assignment Spreadsheet



<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
  | fw01,edge01 | web01,nginx | log01 | jump | rw01,traveler | wks01 | fw-mgmt | mgmt01(linux) | wazuh(mgmt) | mgmt02(windows) | ca
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
User | WAN/24(Different for each) | DMZ/29 | LAN/24 | DMZ/29 | DMZ/29 | DMZ/29 | WAN/24(Different for each) | LAN/24 | LAN/24 | MGMT/28 | LAN/24 | MGMT/28 | MGMT/28 | MGMT/28
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
lily.pouliot | 10.0.17.140 | 172.16.50.2 | 172.16.150.2 | 172.16.50.3 | 172.16.50.5 | 172.16.50.4 | 10.0.17.40 | 172.16.150.50 | 172.16.150.3 | 172.16.200.2 | 172.16.150.10 | 172.16.200.10 | 172.16.200.11 | 172.16.200.12
<!--EndFragment-->

Please consider changing all default passwords to ones known only by you. An exposed system with a known password in the cyber.local lab environment exposes you to attack from anyone who can route to your VM.

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-62636486-7fff-606f-f7ae-c7689bf235d6"><div dir="ltr" style="margin-left:0pt;" align="left">
System | Username | Password | Notes
-- | -- | -- | --
All CentOS / Rocky VMs | root | Ch@mpl@1n!22 |  
All CentOS / Rocky VMs | champuser (if present) | Ch@mpl@1n!22 |  
xubuntu VMs | champuser | Ch@mpl@1n!22 |  
Ubuntu Servers | champuser | Ch@mpl@1n!22 |  
pfsense | admin | pfsense |  
Windows 10 | champuser | Ch@mpl@1n!22 |  
Server 2019 | Administrator | no password | Please set the password
vyos | vyos | Ch@mpl@1n!22 |  
Kali Linux | champuser | Ch@mpl@1n!22 |  
</div></b><!--EndFragment-->


## Lab 1.1 - Steps

The figure below can appear daunting, but we are going to build this architecture one step at a time.  Our tasks will include establishing a host on the WAN called rw01 (road warrior 1), configuring a firewall and adding two hosts to our DMZ network.

Take a look at your network and IP assignments. These can be found on the course CANVAS Home Page Under Resources.  The illustration below shows an example of a student's IP assignments.  An important thing to note is that any WAN IP address such as the first interface on fw01 and rw01 are different for each student.  The italicized IP addresses are the same for all.


![{1B32CDBA-0031-4760-BEDB-C1E519A4DFE3}](https://github.com/user-attachments/assets/e1a695e6-e9b1-4a43-aebc-2fa8a5f0d7eb)

DMZ:
> A Demilitarized Zone is a perimeter network that protects and adds an extra layer of security to and organization's internal local-area network (LAN) from untrusted traffic.

Palo Alto:
> Best Enterprise firewall 
> 
> 300k to 1 Mil (very expensive!)

Why Two Firewalls?:
> Can set and allow specific ports and be filtered twice before entering Internal Networks
>
> Ideal solution is to have two 

NGFW:
> Next Generation Firewall  

HINTS:
> In a yaml config you cannot use tabs you have to use spaces
>
> check if DHCP is there with ipconfig/all and look for DHCP Enabled
>
> NAT config and Enable DNS forwarding (Gateway and DNS)
>
> ens192
>
> sudo systemctl restart NetworkManager
>
> Install and start HTTP server
>
> Firewall configuration (firewall-cmd --permanent --add-service=http)
>
> Configure rsyslog (either write it or enable one that is already there, don't have both of them. uncomment the one that is already there)
>
> even if the log is coming from UDP or TCP, accept it.
>
> Allow firewall ports for syslog (514)
>
> rw01 - modify netplan, sending it through DMZ change route, and change gateway to 10.0.17.10
>
> On Web01 have either UDP or TCP
>
> defining firewall rules in webserver in logsever (define on all servers) *configre rsyslogs to send logs to log1
>
> If everything is configured well, you should be able to SSH your servers

## Include Image from class

## Lab 1 - Overview and checklist

In this lab, you will be completing the following configurations.  This is just to give you a picture of where you are headed with the lab - and following the steps below the list will get you there!

### Rw01: 
This is the “road warrior” linux laptop.  A computer that sits outside your organization's network
* Add sudo user
* Configure IP configuration (ip, mask, gateway etc.)
* Configure IP route to direct certain traffic to the organization’s DMZ

### Fw01:
This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
* Add and set adapters in VSphere
* Configure hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

### Web01: 
This is the organization's CENTOS web server in the DMZ
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as a web server
* Configure as rsyslog client

### Log01:
This is the organization’s CentOS log server (in DMZ for now)
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as rsyslog server

***

## Configuring rw01

Login to https://vcenter02.cyber.local from a champlain networked computer.  Use the HTML5 client.

rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. Find the Virtual machine's settings and ensure that your system is on the correct network.

> Actions - Edit Settings

![image](https://github.com/user-attachments/assets/6628249f-46ed-4d30-802f-85f5359199c8)

Secure your champuser default account by changing the password
> Pass: Gu!nea

![image](https://github.com/user-attachments/assets/b6f51949-6367-4c70-a978-23f74020d97e)

Add a new sudo user called yourname
> lily
> Pass - the same

![image](https://github.com/user-attachments/assets/1dbe3c94-7626-417e-ae85-2c818bdb3cc7)

Set your hostname

![image](https://github.com/user-attachments/assets/730cb6ef-3e1c-4171-bb7b-ab4e097374ae)

Make sure you have a static ip that matches the one in the IP assignments spreadsheet.
> Click on the network icon on the top right
>
> Edit connections
>
> Wired Connections 1 - Then the setting symbol 
>
> IPv4 settings - Add Additional Static Addresses

Configure your network based upon your Network and IP Address Assignment.  DO NOT USE THE EXAMPLE IP ADDRESS.  Your Default Gateway and DNS will be 10.0.17.2.  Find this IP address on the diagram. 

![image](https://github.com/user-attachments/assets/95555db9-d4da-47d9-9e44-1113c647d591)

![image](https://github.com/user-attachments/assets/b11ebcae-32a6-4e22-a0a0-e2ac95d52987)

> Go back to vSphere and restart the client using Restart Guest OS

### Deliverable 1:  
Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.

![image](https://github.com/user-attachments/assets/74335f5f-e061-4856-bb8a-b22b490665bc)









