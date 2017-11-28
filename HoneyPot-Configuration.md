# Building the HoneyPot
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




