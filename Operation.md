The HoneyPot is a Digital Ocean Droplet with a routable IP address. Once configured, we immediately saw denials in /var/log/messages:
```
Nov 26 20:02:21 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=95.68.93.214 DST=67.205.131.5 LEN=40 TOS=0x00 PREC=0x00 TTL=54 ID=54928 PROTO=TCP SPT=41916 DPT=23 WINDOW=54468 RES=0x00 SYN URGP=0 
Nov 26 20:03:26 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=223.246.114.11 DST=67.205.131.5 LEN=52 TOS=0x00 PREC=0x00 TTL=49 ID=11693 DF PROTO=TCP SPT=54602 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0 
Nov 26 20:03:28 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=78.38.35.2 DST=67.205.131.5 LEN=48 TOS=0x00 PREC=0x00 TTL=108 ID=30055 DF PROTO=TCP SPT=56302 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0 
Nov 26 20:03:43 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=202.177.226.181 DST=67.205.131.5 LEN=40 TOS=0x00 PREC=0x00 TTL=49 ID=28403 PROTO=TCP SPT=54152 DPT=23 WINDOW=65184 RES=0x00 SYN URGP=0 
Nov 26 20:03:53 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=174.138.61.43 DST=67.205.131.5 LEN=40 TOS=0x00 PREC=0x00 TTL=251 ID=54321 PROTO=TCP SPT=58463 DPT=25 WINDOW=65535 RES=0x00 SYN URGP=0 
Nov 26 20:04:10 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:1b:f0:08:00 SRC=190.216.204.14 DST=67.205.131.5 LEN=52 TOS=0x00 PREC=0x00 TTL=117 ID=23958 DF PROTO=TCP SPT=63124 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0 
Nov 26 20:04:48 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:17:f0:08:00 SRC=41.32.63.165 DST=67.205.131.5 LEN=52 TOS=0x00 PREC=0x00 TTL=112 ID=31798 DF PROTO=TCP SPT=53252 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0
```

We added the following in `/etc/crontab` to generate a new list of hostile IP's once an hour:
```
0 * * * * root /usr/local/sbin/get_ips.sh
```
The get_ips.sh shell script is one line of code which parses each denial to the following:
```
Nov 23 13:35:27 101.108.95.120
Nov 20 04:47:09 101.108.95.4
Nov 10 22:13:09 101.109.106.178
Nov 13 08:13:53 101.109.120.28
Nov 15 09:34:29 101.109.137.107
Nov 17 14:33:14 101.109.164.54
...
```
At the bottom of every hour we update the SQLite DB containing the Mon/Day/Time/IP :
```
30 * * * * root /usr/local/sbin/update_db.py
```
This updates the database which we store in `/var/tmp/ip.db` .

Next:[Client Configuration]()
