# Introduction to Network and Security Controls

## Phase One: Record!!

## The Course

General:
* Fast paced and hands-on
* Relies on knowledge and skills from previous years (SYS255/265,NET215)
* Building block approach which can be very unforgiving if you fall behind
* Each week depends on the week before

Final Project:
* Researching and deploying a new network security control that was not covered during the course

**Mid Term Assessment but No Final Exam**

***

## Communications

I (instructor) will: 
* As soon as we are aware of any pending changes we will communicate with you
* Any changes to class scheduling (Not Meeting Next Week)
* Check Canvas (I will use Canvas Announcements)
* Connect with you if I see you’re struggling (Your grade is WYSIWYG)
* Grade you consistently, If you lose a point, you will know why.
* Treat you with respect, as an adult and model a tech-lead to engineer relationship

You (students) will:
* Communicate with us any time you’re going to miss a class
* Communicate with me if you believe there is an error in grading (this happens, particularly if you have unorganized tech journal)
* Miss >2 classes without excuse and you will fail
* If you miss a class you are responsible for contacting us and completing assignments in a timely fashion
* If you’re having difficulty Schedule Office Hours

***

## Office Hours

Ireland: 215D
* Feel free to use Google Space – For any issues
* Let everyone contribute to Solving issues 
* We meet and work through the issue

[By Appointment](https://calendar.app.google/PEBqDaW8CeM3vUGBA)

***

## What I like to see

Engaged Students who:
* Point out a mistake in the lab (these are refreshed every semester)
* Point out a better way of doing something I've demonstrated
* Embrace documentation tasks as a critical part of Systems Administration
* Help each other out!

***

## Things that will get you the stink eye

Absences:
* Informal work with your peers during lab time is critical to a successful course outcome.

Tardiness:
* I start on the dot.
* I've been late once in the last 6 years (but still got to class before any student)
* IMO Showing up consistently late is:
* * Distracting
* * Disrespectful to your peers and instructor
* * An indication of your level of seriousness for the class

Doing SECXXX course work because you are behind in that one too

Leaving right after the lecture

Failing Silently

Asking for help after the due date

***

## Late work

5% off the top

All work from first ½ of course due by midterm week

All work from second ½ course due by final week

***

## Participation

You are engaged in the course

Not a passive bystander

Cyber is a team sport, so let’s treat it as such

Work to solve the problem before asking for help

You use your time wisely

You are prepared

Complete reading and labs before next class

You are helpful to your classmates on areas you have mastered

***

## Asking for Help

1. Before asking for help, troubleshoot the problem, then ask
1. Do not ask for help without doing step #1
1. Help request should include but not limited to: what you did, how, why, etc and why you love step #1
1. Or come visit me during my office hours (highly recommended) where you can tell me about #1
1. You may actually ask your neighbor (unless specifically told not to)
1. Providing help does not mean touching someone else's keyboard to type in a vyos command.  That is actually not helping.

***

## Journaling

Journaling will be an element of all assignments.  In implementing security controls like firewalls and logging systems, winging it rarely works particularly if you have a lot to do and just a little time to do it.

Take copious notes on:
* The technical configuration of your security controls
* Make notes to your future self on those areas you struggled with
* Those with awesome notes will make short work of the assessment

***

## Enterprise Network & Security Controls

* What is an “Enterprise”?
* An examination of some of the more common enterprise and network security controls
* Focus on those typically found on the perimeter or between zones of trust
* How do these controls fit in overall scheme of enterprise security management.

The Book: **Enterprise Cyber Security**

***
***
***

# The First Lecture

## Enterprise and Network Security

When we speak of Perimeter Security, we are talking about those controls that we deploy between areas of different trust:
* WAN-to-DMZ
* DMZ-to-WAN
* LAN-to-WAN
* DMZ-to-LAN
* Workstations-to-Workstations
* Servers-to-WAN
* VPN Road Warrior to LAN
* Site A – Site B
* Domain to Forest
* Domain to Domain
Increasingly there is the discussion of zero trust where every connection is eyed with suspicion

In the end, we are trying to protect the enterprise's assets, data, networks and people:
* What information and associated assets does the business need to carry out its mission?
* Where is the data and what controls are in place to protect it both at rest and in transit.
* Who/what needs access to it?
* How can we recover from disaster?

***

## The Security Perimeter

You cannot defend a network or its attached assets and data if you lack visibility of those things you are charged to defend.  

The security perimeter traditionally
* Binds computing/information assets you have security responsibility over
* Describes physical + logical separations between areas of different trust
* Often represented with physical + logical network diagrams
* It is a term that some consider somewhat antiquated.  
Why?

***

## Situational Awareness

It is very rare that you will build a network from scratch...

There will likely be:
* Legacy Systems
* Unmanaged Systems
* Patchwork of interconnected systems and trust due to mergers and acquisitions 
* Poor planning and configuration management

How do you get a handle on all of this?

***

## Visualization Helps

![{7477C217-50C3-439C-9879-41BA16ACA5FE}](https://github.com/user-attachments/assets/d907d529-1bd2-4017-9735-32e1b4eb5c54)

***

## A Small Network Diagram

![{12C43388-01D9-4111-B101-BF89FDAF376F}](https://github.com/user-attachments/assets/8e7f76cf-13e5-4846-863c-78568f197afc)

***

## Larger, with emphasis on IDS

![{135B2A37-FD62-4E45-8B05-70C302DB4A43}](https://github.com/user-attachments/assets/b8aa16d0-5873-4d3d-89d0-08224fdd9ddb)

*** 

## How do you find your assets?

Think about passive and active enumeration from pen testing.

Static Documentation

Network Discovery

Service Enumeration

Network Management Consoles

Agents

Start shutting down switch ports and wait for complaints?

* Yes, it could be “effective”… until the boss arrives

***











