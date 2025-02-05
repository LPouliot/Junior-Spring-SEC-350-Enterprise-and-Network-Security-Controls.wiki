# Lab 1.1 - Routing and DMZ

## Pre-Lab: Start Tech Journal

Many of the commands and configurations used in this lab will be repeated throughout the course. Therefore, creating a well organized and thorough Tech Journal is critical to success.  Deliverables 9 and 10 of the lab require submission of your Tech Journal.  Instead of completing at the end, it is ideal to collect your notes as you go through the lab.

## Student IP assignments

[IP Assignment Spreadsheet](https://docs.google.com/spreadsheets/d/1QfUMFhFyiDqfvJU24Fav5s71LYY_LKGA/edit?usp=sharing&ouid=103625342804503359069&rtpof=true&sd=true)

[Default Passwords](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit?usp=sharing)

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
> Special IP - 10.0.17.40

Login to https://vcenter02.cyber.local from a champlain networked computer.  Use the HTML5 client.

rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. Find the Virtual machine's settings and ensure that your system is on the correct network.

![image](https://github.com/user-attachments/assets/7d9e2e93-4879-4b21-9a53-e7d5b7707280)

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
>
> Create a Snapshot!

### Deliverable 1:  
Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.

![image](https://github.com/user-attachments/assets/74335f5f-e061-4856-bb8a-b22b490665bc)

## Configuring basic routing on fw01

![image](https://github.com/user-attachments/assets/41bcc745-cccb-40ad-8916-d897e5e0f92f)

vyOS is a fully functional but console based network appliance and it is a favorite among networking and security professionals.  Today we are going to deal with it as a **router**, saving firewall functionality for another class.  

Your job will be to join fw01’s three network interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks.

Adjust the network adapter settings so that they look like this.  Pay particular attention to the mapping of the Network Adapter to the named interface.  You will need to add the third interface.

![image](https://github.com/user-attachments/assets/748370c5-3b02-4221-b2f3-dd183637ffde)

**Pay very close attention to your IP and Network assignments, as a mistake here may cause problems for not just you but other students as well.**

### Configure, Commit, Save and Exit … Learn this!

VyOS configuration is very similar to Cisco.  **Changes are made to the running configuration by entering “configure” mode.**  

These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command.

> Logging into the default, use the default user and password! 
>
> type configure to start making changes
>
> host-name - fw1-lily

![image](https://github.com/user-attachments/assets/a4c2d06d-4910-4af5-a79d-479845b77bcb)

Repeat exit until you get to a login prompt. Then you should see your new hostname, so go ahead and log in back to configure.

> Logging into the default, use the default user and password!

Accurate hostnames are very important in security logging and monitoring scenarios.  Make sure you do this or the default name (localhost) will be displayed in the logs, thus making it very difficult for you to determine which system produced a given log entry.


## Interface Assignment

### Note:
irst, check if any interfaces are configured with a dhcp. If it is, then you will need to run the delete command as seen below to delete the DHCP configuration. If there is no dhcp configuration, then you do not & can skip it.
> Show Interfaces (the command to see)

> Did not see dhcp, but if there was, the command is:
>
> configure 
>
> delete interfaces ethernet eth(num) addresses dhcp 
>
> commit
>
> save

You should always set a description on each interface.

![image](https://github.com/user-attachments/assets/1efba6c8-0e1d-4695-bcad-209f53544b45)

Do the same for  eth1 (DMZ) and eth2 (LAN).  Make sure you commit and save and exit such that show interfaces now looks like this:

![image](https://github.com/user-attachments/assets/02abd2d2-e44e-4ea0-94fa-5cb61ab40e56)

Set your DMZ and LAN interfaces to the common IP addresses shown in the spreadsheet.  Your IPs for DMZ and LAN should be identical to those shown below.  Your WAN IP Address will be individual.

> eth0 - SEC350-WAN:  IP - 10.0.17.140 | Mask - 24
>
> eth1 - SEC350-DMZ:  IP - 172.16.50.2 | Mask - 29
>
> eth2 - SEC350-LAN:  IP - 172.16.150.2 | Mask - 24 

> Command: set interfaces ethernet eth(num) address (IPADDRESS)/(MASK)
> 
> Remember: configure - commit - save - exit

> _To delete specific interfaces_
>
> delete interface ethernet eth(num)

![image](https://github.com/user-attachments/assets/c684171c-8928-46c3-b78c-009b19315c89)


## Gateway and DNS

The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  

We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.

### Note: 
Notice the “set system name” entry below … Vyos allows for Tab Completion, as well as displaying available commands. 

![image](https://github.com/user-attachments/assets/c847b253-89c8-4eab-80af-bda1d792a785)


### Deliverable 2.  
Successfully ping google.com and provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/a4f5e48b-8875-4c5f-87bb-76ccdc4ab226)

## Configuring web01

Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

![image](https://github.com/user-attachments/assets/e8f5e369-6e49-4a22-b6fd-18406e6b7a78)

![image](https://github.com/user-attachments/assets/b6c17fe7-72cd-4e77-af78-620ddebf7acf)

You should recall how to set an IP address and hostname in CentOS Linux (SYS 255), so this process should be rather familiar.  Remember: the DMZ is a /29, and not a /24.

### [Notes from SYS265-Lab05 / Automation with Ansible](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9006)

> Ip Addr- 172.16.50.3/29
>
> Gateway: 172.16.50.2
> 
> DNS Server: 172.16.50.2

How to make the changes:
>
> nmtui 

![image](https://github.com/user-attachments/assets/b00ccfa3-321c-41fd-b641-5bb81de3e36b)

Set system hostname

![image](https://github.com/user-attachments/assets/2650d30d-6844-4b15-adb7-5a35372625ee)

Restart the network

> systemctl restart NetworkManager
>
> systemctl status NetworkManager

Add a sudo user called "yourname"

Make sure to change the password for root and the default password for champuser to something you know and that others do not.

> useradd lilyadmin
>
> passwd lilyadmin
> 
> usermod -aG wheel lilyadmin

log into new admin

You will need to set the IP/Netmask, Gateway, DNS Servers and Automatically connect.  Note that the DMZ interface of fw01 is pingable from web01.

![image](https://github.com/user-attachments/assets/2f76c6a4-fc66-4e4b-847f-f4b4517e1a7f)

> ifconfig 

For systems in the DMZ, your **gateway and DNS server** will be the DMZ interface on fw01 or 172.16.50.2

![image](https://github.com/user-attachments/assets/b75f777a-a503-46e7-a6c9-70614bcc7fa7)

Try to ping google.com or 8.8.8.8 from web01.  

It will fail because fw01 is not configured to translate IP addresses from the DMZ yet, nor is it configured to forward DNS from the DMZ Subnet.  

Take special note of the broadcast address.  A /29 is a lot smaller than a /24 isn't it?

![image](https://github.com/user-attachments/assets/ee382182-61c2-4d38-a12c-96780b4efbb9)

## Configuring fw01 for NAT and DNS Forwarding on fw01.

> configure
>
> set nat source rule 10 description "NAT FROM DMZ to WAN"
>
> set nat source rule 10 outbound-interface eth0
>
> set nat source rule 10 source address 172.16.50.0/29
>
> set nat source rule 10 translation address masquerade
>
> commit
>
> save
>
> show nat source rule 10

![image](https://github.com/user-attachments/assets/76465f40-2472-4b0a-bf05-64c865f61baf)

On web01, you should now be able to ping by IP address, but not hostname yet:


### Deliverable 3:  
Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com

![image](https://github.com/user-attachments/assets/870d2ceb-5b06-41d1-96ad-4360e7a45d36)

## Configuring fw01 for DNS forwarding

Tell fw1 to forward DNS requests from the DMZ interface.

> config
> 
> set service dns forwarding listen-address 172.16.50.2
>
> set service dns forwarding allow-from 172.16.50.0/29
>
> set service dns forwarding system
>
> commit 
>
> save

You should now be able to ping resolve DNS

### Deliverable 4:  
Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.

![image](https://github.com/user-attachments/assets/cbf04433-1f06-4407-b6e0-9704c155c0be)


## Configuring log01

We are going to _initially_ put our log server on the DMZ network, & later we will place this server in a segmented area of our network.

![image](https://github.com/user-attachments/assets/08bccae6-9bde-496f-862c-2d8352f9d2ce)

**Make sure log01 is on the DMZ network.**

![image](https://github.com/user-attachments/assets/b010fd2d-c25d-4a17-9759-2aa922b91e34)

Configure log01 with an IP address ending in .5.
>
> IP: 172.16.50.5/29
>
> Gateway: 172.16.50.2
> 
> DNS Server: 172.16.50.2

![image](https://github.com/user-attachments/assets/0e2c5c39-901c-4ca3-8ee1-cb3f4fff1cb5)

Set system hostname

![image](https://github.com/user-attachments/assets/025e123c-c5c6-43fd-a465-c4c962d7e53b)

Restart the network

> systemctl restart NetworkManager
>
> systemctl status NetworkManager

Add a sudo user called "yourname"

Make sure to change the password for root and the default password for champuser to something you know and that others do not.

> useradd lilyadmin
>
> passwd lilyadmin
> 
> usermod -aG wheel lilyadmin

log into new admin

> sudo firewall-cmd --permanent --add-port=514/udp
>
> sudo firewall-cmd --permanent --add-port=514/tcp
>
> sudo firewall-cmd --reload


## Deliverable 5:  
Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01

![image](https://github.com/user-attachments/assets/a03a06a6-530f-4ba8-9853-9f7c9a95b08a)

## Configuring httpd on web01

Figure out how to Install (if not already installed for you), enable and start httpd.

Install and Start HTTP Server (httpd)
>
> sudo yum install -y httpd
>
> sudo systemctl start httpd
>
> sudo systemctl enable httpd
>
> sudo systemctl status httpd

![image](https://github.com/user-attachments/assets/99799bcd-02c3-4a50-8778-e2811926d1a7)

## Configuring firewall on web01

Figure out how to add either the ports (80,443 TCP) or services (http, https) required for your http server.  

Firewall configuration for HTTP/HTTPS:
>
> sudo firewall-cmd --permanent --add-service=http
>
> sudo firewall-cmd --permanent --add-service=https
>
> sudo firewall-cmd --reload


## Testing httpd on web01 from rw01

rw01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface.  

We do this with a static route on rw01. 

In this case, we are saying that anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.140 router.

> Edit connections 
> 
> Wired connection 1 - setting symbol
>
> IPv4
>
> Routes...
>
> Add 

![image](https://github.com/user-attachments/assets/46da899c-f835-4ace-bae8-4ef7a53712bf)

> OK
>
> SAVE!!

![image](https://github.com/user-attachments/assets/e24e0238-1405-4744-ba25-bad83b604581)

Make sure to restart your network through the gui or from a privileged terminal command.
>
> systemctl restart NetworkManager.service.

## Troubleshooting 

rw01 is not connecting to HTTP://172.16.50.3. It is set to use 10.0.17.2 as the default gateway, but it needs a static route for the DMZ network (172.16.50.0/29). to route through fw01's WAN interface (10.0.17.140)

> sudo nano /etc/netplan/01-netcfg.yaml

![image](https://github.com/user-attachments/assets/c897c18a-92b6-4541-9d56-51321a298ebe)

> sudo netplan apply
>
> 

Then on Rw01, change the gateway to 10.0.17.140

![image](https://github.com/user-attachments/assets/c5401aa6-5ac8-476b-9840-4cbc56e541d7)

## Deliverable 6:  
Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.

NOTE: make sure to type http://172.16.50.3 as the browser may default to https

![image](https://github.com/user-attachments/assets/f89d092a-84ed-4ef6-a4fd-079f5d1d781a)


## Configuring rsyslog services on log01

### [How To View and Configure Linux Logs on Ubuntu, Debian, and CentOS](https://www.digitalocean.com/community/tutorials/how-to-view-and-configure-linux-logs-on-ubuntu-debian-and-centos)

NOTE: rsyslog should be installed and running on log01 (systemctl status rsyslog) If rsyslog is not present, figure out how to install it.

Check if rsyslog is  installed on web01:

> rpm -q rsyslog
>
> sudo yum install -y rsyslog
>
> sudo systemctl status rsyslog
>
> sudo systemctl enable --now rsyslog
>
> sudo firewall-cmd --list-all
>
> sudo firewall-cmd --permanent --add-port=514/udp
>
> sudo firewall-cmd --permanent --add-port=514/tcp
>
> sudo firewall-cmd --reload
>
> sudo firewall-cmd --list-all 

![image](https://github.com/user-attachments/assets/5f660c8b-d579-433b-95bb-d5bc9cc27d6a)


log01 will be receiving syslog traffic from fw01 and web01.  Figure out how to allow UDP and TCP 514 for syslog traffic **permanently.** 

On web01: 

> sudo nano /etc/rsyslog.conf 

![image](https://github.com/user-attachments/assets/f08bfc3f-9710-444a-8bec-a5888731cbfc)

logger -n 172.16.50.5 -P 514 "Test log from web01"

On log01:

>
> sudo systemctl restart rsyslog
>
> sudo tail -f /var/log/messages

![image](https://github.com/user-attachments/assets/b083c6a1-8891-475d-8fc8-d50686c48643)

On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp.  Uncomment the appropriate lines (see below) and restart the rsyslog service.

![image](https://github.com/user-attachments/assets/8a7dd3f0-36c2-4924-95e3-c78eb8a0099d)

> sudo systemctl restart rsyslog

You can check to see if rsyslog is listening appropriately to these ports 

![image](https://github.com/user-attachments/assets/a19667dd-31b7-4cb8-b5f3-980c3401a5af)


## Configuring rsyslog client on web01

NOTE: rsyslog may not be installed and running on web01. Use systemctl status to test.  If it is not, easy to install with “yum install rsyslog” 

![image](https://github.com/user-attachments/assets/dc71bb49-d0cb-49aa-9703-a992183e0b77)

Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01

the line in sec350.conf means:
* user=syslog facility
* notice=syslog priority
* @=UDP, @@ means TCP, so we are only going to send UDP
* 172.16.50.5=Remote Syslog Server

Configure rsyslog to send logs to log01 via web01:

On web01

> sudo nano /etc/rsyslog.d/sec350.conf

![image](https://github.com/user-attachments/assets/135a0f63-3cea-4e26-bf1f-f77c2ad2fc50)

> sudo systemctl restart rsyslog
>
> sudo systemctl status rsyslog
>
> logger -p user.notice "Test log from web01 to log01"


## Test rsyslog messaging from web01 to log01

On log01: 

> sudo tail -f the /var/log/messages

On web01, use the local logger utility to send a syslog message

> sudo systemctl restart rsyslog
>
> logger -t test TESTFROMWEB01TOLOG1
>
> If it does not work: logger -n 172.16.50.5 -t test: TESTFROMWEB01TOLOG01

### Deliverable 7:  
Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.  It should look like the last line:

![image](https://github.com/user-attachments/assets/1f9d683b-8227-45ff-a51c-e0b2621df848)

## rw01->SSH->web01->SSH->log01

From rw01, use a SSH session to login to web01, from that SSH session login to log01.

rw01 to web01

> ssh lilyadmin@172.16.50.3

web01 to log01

> ssh lilyadmin@172.16.50.5

### Deliverable 8:  
Provide a screenshot that shows this layered ssh session.  It should look similar to this:

![image](https://github.com/user-attachments/assets/4345f827-12ff-4d18-8ae7-adf7bd988578)

