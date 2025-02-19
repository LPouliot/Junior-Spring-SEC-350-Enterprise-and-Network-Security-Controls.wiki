# VyOS Firewall Notes

![image](https://github.com/user-attachments/assets/8fc93c68-a1bb-4097-bfe4-021ab68dd49c)

## Zones

vyOS and many other firewall vendors have a implement zone based firewalls.  In this case, each zone is tied to an ethernet interface:
* fw01 has 3 interfaces:  LAN, WAN and DMZ, thus we have three zones, and each zone is tied to an interface
* fw-mgmt has two interfaces:  LAN and MGMT, so two zones each tied to an interface

## Zone Policy

Zones can communicate with one another.
* Traffic from Zone A → B gets its own firewall definition
* Traffic from Zone B → A also gets its own independent firewall definition

## DMZ from WAN

WAN → to → DMZ firewall
* Allow tcp/80 from WAN to web01
* start your first substantive rule at 10 and increment by 10.
* rule 1 reserved for either allow all or just established
* The return stamp
* * Allow connections initiated and allowed from within the DMZ to return back through the WAN interface (state established), usually rule 1 

## WAN from DMZ

DMZ → to → WAN firewall
* Allow existing and allowed  connections from the WAN to return through the firewall
* Later we will need to allow things such as NTP and software update through

## All firewall definitions (8 total firewalls)

_fw01:_
* WAN-to-DMZ
* DMZ-to-WAN

* DMZ-to-LAN
* LAN-to-DMZ

* LAN-to-WAN
* WAN-to-LAN


_fw-mgmt:_
* LAN-to-MGMT
* MGMT-to-LAN


## VyOS Firewall- Major Steps

_4 Step Process_

1. Create the zones - one per interface
* E.g. “set zone-policy zone WAN interface eth0”

1. Create the “firewalls”:
* One in each direction between each zone
* * E.g. set firewall name WAN-to-DMZ default-action drop
* So, if two interfaces/zone = 2 firewalls
* Three interfaces/zones = 6 firewalls

1. Assign the firewalls to the zones
* E.g. set zone-policy zone DMZ from WAN firewall name  WAN-to-DMZ

1. Create the rules in the firewalls
* set firewall name DMZ-to-WAN rule X ….

## Technique - Deny, Log and Debug

Start _all_ firewall exercises with a _default drop and log_ and only open up those ports and protocols that are required for operation.

Try an operation you wish to work, and monitor the firewall logs (/var/log/messages) to find out exactly which firewall needs to be adjusted.  Be as specific as possible using filters such as:
* Destination or Source Address
* Destination or Source Port
* Protocol
* Descriptions!

***

# Steps

## Step 1: FW01 - Create the 3 zones - 1 per interface

> set zone-policy zone WAN interface eth0
>
> set zone-policy zone DMZ interface eth1
> 
> set zone-policy zone LAN interface eth2

## Step 2 FW01:  Create the Firewalls

> set firewall name WAN-to-DMZ default-action drop
>
> set firewall name WAN-to-DMZ enable-default-log
-
> set firewall name DMZ-to-WAN default-action drop
>
> set firewall name DMZ-to-LAN enable-default-log
-
> set firewall name LAN-to-DMZ default-action drop
>
> set firewall name LAN-to-DMZ enable-default-log

Also need to create LAN-to-WAN and WAN-to-LAN for 6 total

Sets default action and turns on logging

## Step 3 FWO1: Assign the Firewalls to the Zones

The zones are assigned to the interface and the firewalls are created. 

Now, need to assign the firewalls to the zones in the proper direction.

In this case, there are 6 firewall and therefore 6 assignments:

> set zone-policy zone DMZ from WAN firewall name  WAN-to-DMZ
>
> set zone-policy zone WAN from DMZ firewall name  DMZ-to-WAN
>
> set zone-policy zone DMZ from LAN firewall name  LAN-to-DMZ
>
> set zone-policy zone LAN from DMZ firewall name  DMZ-to-LAN
>
> set zone-policy zone LAN from WAN firewall name  WAN-to-LAN
>
> set zone-policy zone WAN from LAN firewall name  LAN-to-WAN


## Step 4 FW01 - Create the Rules per firewall

Example Rules for FW01:

_DMZ-to-LAN_
* Rule 1 accept established
* Rule 10 accept dst 172.16.200.10 514/UDP

_DMZ-to-WAN_
* Rule 1 accept established
* Rule 10 accept src 172.16.50.3 dst port 123/UDP
* Rule 20 accept src 172.16.50.4

_LAN-to-DMZ_
* Rule 10 accept dst 172.16.50.3 80/TCP
* Rule 20 accept dst 172.16.50.4 3128/TCP

_LAN-to-WAN_
* Rule 1 accept established

_WAN-to-DMZ_
* Rule 1 accept established
* Rule 10 accept dst 172.16.50.3 dst port 80/TCP

_WAN-to-LAN_
* Rule 1 accept established

## FW-MGMT Notes

2 Zones:
* LAN - eth0
* MGMT - eth1

2 Firewalls
* MGMT to LAN
* LAN to MGMT

2 zone to firewall assignments
* LAN from MGMT is firewall MGMT-to-LAN
* MGMT from LAN is firewall LAN-to-MGMT

Rules...

## IMPORTANT: Checking your current firewall settings

“Show” commands are really helpful when working with and troubleshooting VyOS firewalls

Will show the firewalls and rules:
> “Show firewall” 

Will show the zone interface assignments and the mapping of firewalls to zones
> “Show zone-policy”

`“Show”` all by itself is great - as it shows you the full configuration for the device

## The Lab 4.1

We are going to use the deny, log and debug based approach to create enterprise firewall rules on both our fw01 and mgmt firewalls.

* The lab walks you through fw01 configuration
* There is far less guidance for fw-mgmt, but you should be able to use the lessons you learned on fw01
* In a follow-on lab, we will fine tune the lab to add other supporting services and traffic flows.


