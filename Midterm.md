# SEC 350: Practical Assessment 

![image](https://github.com/user-attachments/assets/5dd2fb9a-7c88-4908-9f8f-3b93d56af811)

## Assessment Description

For the assessment, you will be given a 3 zone network to configure that consists of:
1. traveler)  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
1. edge01)  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
1. nginx01)  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
1. dhcp01)  A LAN based dhcp server running Ubuntu

## Requirements

1. All systems should have an accurate hostname.
1. All Linux systems should have a named sudo or administrator user.
1. The two new ubuntu systems do not have a host firewall enabled, this is ok (for now)
1. wks1, mgmt01 should be able to surf the internet.
1. wks1, mgmt01 should be able to navigate to nginx01
1. mgmt01 should be able to ssh to nginx01
1. nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh
1. nginx01 should have a custom web page (practice this on jump)
1. traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
1. traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
1. dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
1. WKS1 should use dhcp addressing

## Make Sure:
1. Get all communications working BEFORE creating zones and locking down the firewalls. 
1. Make sure to link your firewalls to the appropriate From and To zones.
1. Make sure you have the correct netmask on all Linux systems.
1. Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…).
1. Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
1. Don't forget to look at /var/log/messages to debug firewall issues.
1. Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address. 

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8fe64dcc-7fff-32a8-0701-822ef81c5e85"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"></li></ol><div dir="ltr" style="margin-left:0pt;" align="left">
VM Name | Type | Zone/Mask/IP
-- | -- | --
Edge01 | Vyos | WAN/24 (10.0.17.140)(DfG) - DMZ/29 (172.16.50.2)(DfG) - LAN/24 (172.16.150.2)(DfG)
Fw-mgmt | Vyos | LAN/24 (172.16.150.3)(DfG) - MGMT/28 (172.16.200.2)(DfG)
Nginx | Ubuntu | DMZ/29 (172.16.50.3)
Jump | Ubuntu | DMZ/29 (172.16.50.4) Changed to 172.16.150.12
Traveler | Windows | WAN/24 (10.0.17.40)
Wks01 | Windows | Picking up the DHCP address (not static)
Mgmt01 | Linux | LAN/24 (172.16.150.10)
Wazuh | Ubuntu | MGMT/28 (172.16.200.10)
Mgmt02 | Windows | MGMT/28 (172.16.200.11)

</div></b><!--EndFragment-->

## [Default Passwords](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit?tab=t.0#heading=h.m87nwp9nkyur)

## edge01 - Network Configuration

Assign the existing two interfaces to WAN and DMZ respectively, add a third interface and assign it to the LAN. On the WAN interface, the upstream gateway and DNS should be assigned to the class gateway: 10.0.17.2

> Used Lab 1, 2.2, and 3.1 for configurations

## edge01 routing requirements
* Set your Hostname to edge01-your name
* Configure gateway, dns and all three ip addresses
* Set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface, don't forget to include the MGMT source network
* Forward DNS requests from DMZ and LAN interfaces and their networks.  Don't forget to also accept MGMT traffic
* on edge01 Add RIP, advertising the DMZ Network (you may need to restart fw-mgmt for this relationship to work) 

> Used Lab 1, 2.2, and 3.1 for configurations

**For both edge01 requirements:**

```
# can be found in the output.txt file
set interfaces ethernet eth0 address '10.0.17.140/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'SEC350-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'SEC350-LAN'
#
set nat source rule 10 description 'NAT FROM DMZ TO WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
#
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
#
set nat source rule 110 outbound-interface 'eth0'
set nat source rule 110 source address '172.16.150.0/24'
set nat source rule 110 translation address 'masquerade'
#
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
# On fw-mgmt, RIP on eth0 must be enabled and advertised
#
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set system config-management commit-revisions '100'
set system console device ttyS0 speed '115200'
set system host-name 'fw1-lily'
set system name-server '10.0.17.2'
```

## nginx

Network Segment:  SEC350-DMZ

Set your hostname to nginx-yourname

Configure networking

Create a sudo user with your name, and use it instead of champuser, change the default champuser password 
>
> sudo adduser lily-admin
>
> sudo usermod -aG sudo lily-admin


> sudo nano /etc/netplan/01-netcfg.yaml

![image](https://github.com/user-attachments/assets/ceae0939-b043-4a00-ad1d-cea73c2214dd)

![image](https://github.com/user-attachments/assets/02c8b9e8-83be-454d-953c-2f892800dc8e)

Install and enable nginx, delete the default welcome page, create an index page with your hostname as its content

[Install and configure Nginx | Ubuntu](https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview)

```
sudo apt update
sudo apt install nginx
```

_The default page is placed in /var/www/html/_

```
cd /var/www/html/
rm index.nginx-debian.html
sudo nano index.html
```

For the website itself
```
<html>
<body>
<h1> SEC350 Nginx-Lily's Corner of the Web <h1>
<h2> :] <h2>
</body>
</html>
```

```
sudo systemctl restart nginx
```

### Deliverable 1.  Nginx:  Screenshot showing the current user's group (id command) and a successful ping from nginx to champlain.edu similar to the one below.  The user should be a member of the sudo group. (Note, this is before your firewall zones are active)

![image](https://github.com/user-attachments/assets/9ba5eb7f-3058-4187-9a07-075847278a12)

## traveler

Network Segment:  SEC350-WAN

Configure networking with YOUR ip address

Set the Hostname to traveler-yourname

Create a Named Administrative User
>
> Exit Champ to join new user

This is a WAN system, so make sure the default gateway and DNS point to 10.0.17.2. 
>
> ID: 10.0.17.40 /24
>
> Gateway: 10.0.17.2
>
> DNS: 10.0.17.2

## edge01 port forwarding

On edge01, configure port forwarding such that port 80 to edge01's WAN interface will be translated/forwarded to nginx.  Make sure you have renamed the computer and are accessing it as a named user.

```
set nat destination rule 10 description “HTTP TO NGINX”
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

### Deliverable 2.  Screenshot demonstrating port forwarding from your eth0 address on edge01 (10.0.17.XX) to nginx from traveler similar to the one below.  Also show that your system is named appropriately and that you have a named user.

![image](https://github.com/user-attachments/assets/586aa777-c162-4a68-a632-b5e3926251da)

## nginx wazuh agent

Figure out how to delete the web01 agent from wazuh manager (it is gone and will be replaced by nginx)
>
> su or sudo -i 

![image](https://github.com/user-attachments/assets/b304bba1-2917-4784-a5a6-0c1a45c572d1)

Install a Wazuh Agent on nginx

Run the test shown below. SSH to nginx (from another host) Create a failed login attempt followed by a valid one and elevate to root.  This is shown in the following screenshot.

_Move Jump VM to LAN and give it a new IP address and Default Address_
* ID: 172.16.150.12/24
* Gateway: 172.16.150.2
* DNS: 172.16.150.2

![image](https://github.com/user-attachments/assets/199c733b-b1b5-4984-8c0e-6d0a4269fbe1)

![image](https://github.com/user-attachments/assets/3d7d15b3-49d0-43e2-af5a-60957e105b37)

Mgmt01 to enter Wazuh - _172.16.150.12_

_New Agent_
* Linux Deb amd 64
* Server address: 172.16.150.12
* Agent Name: Nginx
* Existing Groups: linux

_Copy agent command and sshing into Nginx (need to be in su for it to work)  to copy and paste then: _

```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Deliverable 3.  Screenshot on wazuh that shows an invalid ssh user attempting to login to nginx similar to the one above.

![image](https://github.com/user-attachments/assets/4eb58113-e356-43fc-b0e7-3eb4b30574bd)

## edge01 Zones and Firewalls

Create WAN, DMZ and LAN Zones that default drops and logs, and are assigned to the appropriate interfaces

Create the following firewalls and link them to the appropriate zones.  Make sure the default action is drop, and default logging is enabled (this will help you debug).  

```
# FW01 Interface Zones:
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2


# WAN and DMZ:
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ


# WAN-to-DMZ:
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3

set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
set firewall name WAN-to-DMZ rule 1 state related enable 


# May not need
# set firewall name WAN-to-DMZ rule 20 action accept
# set firewall name WAN-to-DMZ rule 20 protocol udp
# set firewall name WAN-to-DMZ rule 20 destination port 53
# set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.2
# set protocols 172.16.50.0/29 next-hop 172.16.50.2 



# DMZ-to-WAN:
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 description “allow established connections back out”
set firewall name DMZ-to-WAN rule 1 state established enable


# DMZ and LAN:
set firewall name LAN-to-DMZ default-action drop
set firewall name DMZ-to-LAN default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set firewall name DMZ-to-LAN enable-default-log
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ


DMZ-to-LAN:
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 description “agent to wazuh”
set firewall name DMZ-to-LAN rule 10 protocol tcp
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10

set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 description “allow connections back out”
set firewall name DMZ-to-LAN rule 1 state established enable


# LAN-to-DMZ:
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 description “allow connections back out” 
set firewall name LAN-to-DMZ rule 1 state established enable


set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 “allow 80/tcp from LAN to web01”
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 10 destination port 80 
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3


set firewall name LAN-to-DMZ rule 11 action accept
set firewall name LAN-to-DMZ rule 11 description “allow 22/tcp from mgm01 to DMZ” 
set firewall name LAN-to-DMZ rule 11 protocol tcp
set firewall name LAN-to-DMZ rule 11 destination port 22
set firewall name LAN-to-DMZ rule 11 source address 172.16.150.10
set firewall name LAN-to-DMZ rule 11 destination adddress 172.16.50.0/29


# LAN and WAN:
set firewall name LAN-to-WAN default-action drop
set firewall name WAN-to-LAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set firewall name WAN-to-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set zone-policy zone WAN from LAN firewall name LAN-to-WAN

# LAN-to-WAN:
set firewall name LAN-to-WAN rule 1 action accept

# WAN-to-LAN:
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 description “allow the connections back out”
set firewall name WAN-to-LAN rule 1 state related enable 
set firewall name WAN-to-LAN rule 1 state established enable
```

### Deliverable 4.  Screenshot from mgmt01 that shows a ssh session to nginx.

![image](https://github.com/user-attachments/assets/093ed065-317b-495a-8dcc-6418733f64a7)

## DMZ to WAN Drop

Nginx is not allowed to surf the internet.  From nginx, attempt to curl https://champlain.edu

The following test should fail due to firewall restrictions:
* nginx->http->champlain.edu

### Deliverable 5.  Provide a screenshot showing a DMZ-to-WAN drop message where the protocol is TCP, DPT=443 and the Destination is the IP presumably associated with champlain.edu

![image](https://github.com/user-attachments/assets/9da91eee-bd2c-45e3-bcd5-e84e90d3224a)

## dhcp

Install a DHCP server on the LAN segment, you can choose your own unused IP in the 172.16.150.0/24 range.  DHCP options should include
* an IP range of 172.16.150.100-172.16.150.150
* a router of 172.16.150.2
* a dns server of 172.16.150.2

_Setting up the DCHP VM_

![image](https://github.com/user-attachments/assets/bdcdce39-7969-4b6e-98be-e8a6ab3cd49d)

```
sudo adduser lilyadmin
sudo usermod -aG sudo lilyadmin
sudo nano /etc/netplan/00-installer-config.yaml
```

_ID: 172.16.150.70/24_

_Gateway: 172.16.150.2 _

_DNS: 172.16.150.2_

![image](https://github.com/user-attachments/assets/e833df59-b93d-48b6-8cbf-694d8b76726f)

```
sudo netplan apply
```

_Install the dhcp server_

```
sudo apt install isc-dhcp-server
```

Configuration for the dhcp server
>
> sudo nano /etc/dhcp/dhcpd.conf

```
default-lease-time 600;
max-lease-time 7200;
    
subnet 172.16.150.0 netmask 255.255.255.0 {
 range 172.16.150.100 172.16.150.150;
 option routers 172.16.150.2;
 option domain-name-servers 172.16.150.2;
}
```

![image](https://github.com/user-attachments/assets/7b5f479b-ca69-45a9-af39-5f0ed009b0fc)

_need to edit /etc/default/isc-dhcp-server to specify the interfaces dhcpd should listen to. replace this with the appropriate interface for the system, that being LAN_

```
sudo nano /etc/default/isc-dhcp-server
```

![image](https://github.com/user-attachments/assets/f0a99989-a1d0-41e8-9ed0-4c9b0c8757ab)

```
sudo systemctl restart isc-dhcp-server.service

sudo systemctl status isc-dhcp-server.service
```

![image](https://github.com/user-attachments/assets/c0c2422a-01d7-467a-a479-a4a59174f9c4)

_In wrks01, remove the following IP address and have it obtain automatically_

![image](https://github.com/user-attachments/assets/67380f21-127e-4162-8299-19a62610fbc3)

## Deliverable 6. Look at the following 

Run the following test on wks01:
* ipconfig /release
* ipconfig /renew
* ipconfig /all

Provide a screenshot similar to the one below that shows your DHCP server information similar to the screenshot below.

![image](https://github.com/user-attachments/assets/1190977d-f812-4d96-8f10-14b636ca4191)

![image](https://github.com/user-attachments/assets/aed31b56-de99-4117-b77c-99fb0ae8ea87)

## Changing firewall rules

So DCHP could ssh/ping Nginx

![image](https://github.com/user-attachments/assets/29039355-00be-4f20-9fbe-d8edf016c797)

### Deliverable 7.  On wazuh, display an agent based security event for dhcp.  You should repeat the invalid user test you did earlier.

![image](https://github.com/user-attachments/assets/bb4c784a-4f1c-4c53-a031-ff48407344a0)


## traveler->jump passwordless ssh

_Attempting to go from Wks01 to Jump as they are on the same LAN network, just have to demonstrate that a passwordless ssh can be made._ 

```
ssh-keygen

# Do not add a password!

scp .\.ssh\id_rsa.pub lily@172.16.150.12:.

# ssh normally 

ls -a  #show hidden files 
mkdir .ssh

cat id_rsa.pub >> .ssh/authorized_keys

ls -a  #show hidden files 

ssh lily@172.16.150.12
```

## Deliverable 8.  Demonstrate that you can functionally ssh into jump using an RSA keypair.  Note, the passwordless functionality is not heavily weighted.

![image](https://github.com/user-attachments/assets/fab3328c-36ee-484c-b690-8e3caaa344a5)

## Deliverable 9.  Demonstrate that wks01 can browse to nginx.  Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/3fd93e21-7b1b-4bfd-9133-36a0f8984cf1)


## Deliverable 10.  Provide a link to your edge01 configuration on github.  Your firewall will be evaluated for correctness and thoroughness.  Your firewall should be formatted as plaintext using the vyos configuration routine shown below.  This is the only github requirement.

```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" | nc termbin.com 99999
```

[Link to Firewall Commands](https://github.com/LPouliot/Junior-Spring-SEC-350-Enterprise-and-Network-Security-Controls/blob/main/Assessment_Full_Firewall)












