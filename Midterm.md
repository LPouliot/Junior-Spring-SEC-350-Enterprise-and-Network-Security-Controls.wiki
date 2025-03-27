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





