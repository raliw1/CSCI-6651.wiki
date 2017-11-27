## Problem Description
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