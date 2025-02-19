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
***
> set firewall name DMZ-to-WAN default-action drop
>
> set firewall name DMZ-to-LAN enable-default-log
***
> set firewall name LAN-to-DMZ default-action drop
>
> set firewall name LAN-to-DMZ enable-default-log

Also need to create LAN-to-WAN and WAN-to-LAN for 6 total

Sets default action and turns on logging










