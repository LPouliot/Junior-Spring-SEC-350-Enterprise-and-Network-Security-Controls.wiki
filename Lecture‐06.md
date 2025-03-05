# Port Forwarding and Jump Boxes

## Port Forwarding

rw01 browsed to eth0 on fw01
* static route is gone to 50 network
* tcp 80 is redirected to the desired host (web01)

similar for ssh access to the jump host

fw01 cannot listen on eth0:22 AND forward 22 to jump so adjust the ssh listen address to an internal one


![image](https://github.com/user-attachments/assets/6576d4d4-c488-4977-8fc5-c4fb9bce9e7b)


## Jump Box

A jump server, jump host or jump box is a system on a network used to access and manage devices in a separate security zone. A jump server is a hardened and monitored device that spans two dissimilar security zones and provides a controlled means of access between them. The most common example is managing a host in a DMZ from trusted networks or computers.
* https://en.wikipedia.org/wiki/Jump_server

## The Basics

The Jump Box is:

> On the DMZ - (Typically SSH and sometimes RDP)
>
> Reached by Port Forwarding
>
> Immune to brute force password attack - (ssh keys)
>
> Heavily monitored
>
> Jump User is unprivileged
>
> Restricted in its ability to communicate to the necessary requirements



