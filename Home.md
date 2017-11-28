# Project: Dynamic Firewall
## Table of Contents
* [Home](https://github.com/raliw1/CSCI-6651/wiki)
* [Architecture](https://github.com/raliw1/CSCI-6651/wiki/Architecture)

### Overview
To properly harden a Linux server that will be exposed to the internet, there are many best practices you must follow. Among them:
* keep your operating system up to date/patched
* keep layered products like web servers (Apache/NGiNX/...) patched and up-to-date
* disable root logins via ssh, use keys, disable password auth
* require users to use sudo to run privileged commands
* limit remote admin access a limited number of hosts or networks
* configure system logging and log rotation to capture all events, ideally a system logs will be sent to a remote server
* disable all services except those absolutely necessary for the server's function
* use a firewall/packet filter
 
Despite following these steps, if you are running a web server you must allow access to TCP ports 80 and 443 for HTTP and HTTPS. Is there a way to minimize your exposure to known hostile parties?

One way to do so is to capture known hostile IP addresses via a HoneyPot running on a separate host. The HoneyPot accepts no connections (other than inbound ssh from a few admin IP's). This host has no purpose other than to field port scans and attacks. The HoneyPot can be used to harvest known hostile IP's to create a real-time blacklist. The blacklist could be communicated to clients such as our web server above. The web server can block these IP's via Firewalld.

We have created such a tool using Python, SQLite and a small shell script. 
