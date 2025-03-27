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

Install and enable nginx, delete the default welcome page, create an index page with your hostname as its content

![image](https://github.com/user-attachments/assets/ceae0939-b043-4a00-ad1d-cea73c2214dd)

![image](https://github.com/user-attachments/assets/02c8b9e8-83be-454d-953c-2f892800dc8e)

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
>
> Move Jump VM to LAN and give it a new IP address and Default Address
-
> ID: 172.16.150.12/24
>
> Gateway: 172.16.150.2
>
> DNS: 172.16.150.2














