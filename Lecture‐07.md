# Assessment Prep

## Architecture

RW is gone, reuse that WAN IP address for traveler

fw1 is gone, reuse WAN IP for edge01 and configure your DMZ and LAN interfaces just as you did for fw1

web01 is history, replace with a new nginx web server

You have a new ubuntu server that will assign DHCP addresses within the LAN

WKS01 should pick up a DHCP address

![image](https://github.com/user-attachments/assets/60fdd259-9c24-44dc-87af-c0cda73d499a)


## Research Tasks

DHCP
* enabling firewall, have to find out what / it is

Nginx Web Server (on any ubuntu system)

How do you delete an agent from wazuh?

Passwordless login from windows 10 to linux

## Snapshots

_Poweroff_, take a snapshot before practicing.  **You get 1 snapshot**

## Grading on Assessment

-0% Get it done in class

-10% > Within 24 hours of assessment end

-25% Before Next Class Meeting

-100% > After Next Class Meeting

## Advice

PREPARE.  Use this time and another 2-3 hour block.

Assessment Environment will be deployed the morning of the assessment.  DO Not touch VMs until authorized to do so.

Academic Integrity

You do not need to work serially through assessment

Save zone activation for last after everything else works
* log flow
* nat destination rules
* various port/protocol requirements

Firewall must be linked to Zones, do this correctly

Restart Services where you've touched a config

Make Sure VMs at outset are on correct segment (LAN,DMZ,MGMT,WAN)
/var/log/messages

fw-mgmt and fw01 had a RIP relationship.  fw01 is no longer there
* Once you have nat and rip on your new firewall, reboot fw-mgmt

this is when Chrome Remote Desktop came up for me on mgmt1

do firewall zones last, after everything else works

## Keep Calm and Carry On

A poor showing on an assessment is not a show stopper

The purpose is to give you a sense of a time constrained task that rests on your shoulders and relies on your preparation

Once class is over, the assessment reverts to being a lab

At that time, you MAY talk to other students who have already completed this assessment about issues and debugging advice.

Assessment MUST be submitted before the next class.

Copy/Paste
* Remember MGMT01 can get to your github site… as well as all the internal systems.

Check the names of the connections (may not always be ens160)

##  Visualize the tasks and their order

## Assessment Prep Assignment

Backing up fw01 configuration commands

nginx web server, nginx dhcp server

ssh practice using wks1




