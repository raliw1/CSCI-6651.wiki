## Software Architecture
Our solution consists of a client piece and a server piece. The server is the HoneyPot and is configured to listen only for inbound ssh connections from a handful of administrator IP addresses. Otherwise, it accepts no inbound connections. All connection attempts aside from admin ssh connections are denied and logged by Firewalld.

A firewall log in /var/log/messages will look like this:

```Nov 26 01:22:40 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:1b:f0:08:00 SRC=114.36.208.71 DST=67.205.131.5 LEN=52 TOS=0x00 PREC=0x00 TTL=112 ID=16169 DF PROTO=TCP SPT=55955 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0```



## System Architecture
This solution is Linux-centric. client.py could be used on non-Linux operating systems provided the destination for the IP list is modified. server