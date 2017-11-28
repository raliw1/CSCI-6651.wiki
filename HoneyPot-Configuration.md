The HoneyPot is a vanilla CentOS 7 installation. Any customizations performed are listed below.

## Updated the operating system
Use yum to apply all patches to CentOS:
```
# yum update
```

## Created user accounts
Use the Linux command useradd to create our user accounts:
```
# useradd -d /home/rra -c "Ricardo Aliwalas" -m rra
# useradd -d /home/avinash -c "Avinash Konatala" -m avinash
```

## Installed ssh public keys
```
$ mkdir /home/avinash/.ssh
$ touch /home/avinash/.ssh/authorized_keys

$ mkdir /home/rra/.ssh
$ touch/home/rra/.ssh/authorized_keys
```
Installed the public keys into ~/.ssh/authorized_keys 

## Lock down access to ~/.ssh/authorized_keys
```
$ chmod 700 /home/rra/.ssh
$ chmod 700 /home/avinash/.ssh

$ chmod 600 /home/rra/.ssh/authorized_keys
$ chmod 600 /home/avinash/.ssh/authorized_keys
```

## Disabled root logins in sshd
```
# grep RootLogin /etc/ssh/sshd_config
PermitRootLogin no
```

## Allow both users to sudo
Add both users to the wheel group 
```
$ grep wheel /etc/group
wheel:x:10:avinash,rra
```
 And uncomment the following in /etc/sudoers (edit via /sbin/visudo) 
```
%wheel	ALL=(ALL)	ALL
```



